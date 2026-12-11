# Entry Usage

> 狀態：Done
> 套件：`com.ciza.entry`
> 讀者：Host。只寫怎麼呼叫；內部結構見 `Feature/Architecture.md`。
> 在 Host 的位置：`Library/PackageCache/com.ciza.entry@*/`，**唯讀**。要改套件請到 repo `Ciza2596/Entry`。

## 目錄

1. [概觀](#1-概觀)
2. [必守規則](#2-必守規則)
3. [Installer](#3-installer)
4. [生命週期](#4-生命週期)
5. [主要 API](#5-主要-api)
6. [存讀檔](#6-存讀檔)
7. [製作資料](#7-製作資料)
8. [慣例](#8-慣例)
9. [不要直接呼叫](#9-不要直接呼叫)
10. [已知限制](#10-已知限制)

---

## 1. 概觀

Entry 是靜態、以型別為 key 的物件註冊表，同時用 Unity 的 `FixedUpdate` / `Update` / `LateUpdate` 驅動一般 C# 物件。

| 元件 | 說明 |
| --- | --- |
| `Entry`（靜態類別） | 給 Host 的 API：`Initialize`、`Release`、`Bind*`、`TryResolve`、`Remove*` |
| `IFixedTickable`、`ITickable`、`ILateTickable` | 進入點：實作後，綁定的物件每幀會收到 Tick |
| `IReleasable` | 進入點：物件從 Entry 移除時呼叫 `Release()` |
| `[Entry]` GameObject | 由 `Initialize` 建立在 DontDestroyOnLoad 場景；轉發 Unity 回呼 |
| Editor 視窗 | `Tools/Ciza/Entry`：列出已綁定的實例、其進入點與 key |

Namespace：`CizaEntry`。沒有 ScriptableObject、沒有子套件、沒有插件依賴。

---

## 2. 必守規則

- **先呼叫 `Entry.Initialize()`。** 在它之前的其他呼叫都會記錄 `[Entry::CheckIsInitialized] Entry is not initialized.`，並回傳 `false` / `null` / 不做事。
- **key 是型別，一個 key 對應一個實例。** 綁定已註冊的 key 會記錄警告並被忽略；舊實例保留。
- **每個具體類別只有一個實例。** 實例以執行期型別儲存。若同類別的實例已綁定，第二次 `Bind` 會把新 key 加到*第一個*實例上，並默默丟棄新物件。
- **key 必須是實例自己的類別、其直接父類別，或其介面之一。** 其他 key（例如祖父類別）會讓 `UnityEngine.Assertions` 檢查失敗。*推測：* 在 Unity 預設設定下（assertion 只記錄 log、不拋例外），綁定仍會成功，所以要把該 log 當成錯誤處理。
- **進入點介面不是 key。** `BindInheritances*` 會略過 `IFixedTickable`、`ITickable`、`ILateTickable`、`IReleasable`；用其中之一呼叫 `TryResolve` 會讓 assertion 失敗。
- **用 `IReleasable`，不要用 `IDisposable`。** Entry 從不呼叫 `IDisposable.Dispose()`，且 `BindInheritances*` 會把 `IDisposable` 當成一般 key。

---

## 3. Installer

沒有 Installer 類別。`Entry.Initialize()` 就是全部的設定：它建立 container 與 `[Entry]` GameObject。不需要參數、設定，也不需要 Host 服務。

透過 UPM 用 repo 的 git URL 加上 `?path=Assets/Plugins/Ciza/Entry/Entry` 安裝（見 repo 的 `README.md`）。

| 插件 | Installer 需要什麼 | 須在本插件之前安裝 |
| --- | --- | --- |
| None | — | — |

---

## 4. 生命週期

```text
Entry.Initialize()            creates container + "[Entry]" GameObject (DontDestroyOnLoad)
Entry.Bind*(obj)              obj starts receiving ticks if it implements a tickable interface
  every frame (by EntryMono):  FixedUpdate -> IFixedTickable.FixedTick(Time.fixedDeltaTime)
                               Update      -> ITickable.Tick(Time.deltaTime)
                               LateUpdate  -> ILateTickable.LateTick(Time.deltaTime)
Entry.Remove*(...)            stops ticks, calls IReleasable.Release()
Entry.Release()               removes all instances (Release() on each), destroys "[Entry]"
```

- Host 不用呼叫任何每幀方法；由 `[Entry]` GameObject 負責。
- `[Entry]` GameObject 被停用或銷毀時（`OnDisable`），包括結束程式與離開 Play Mode，`Release` 也會自動執行。
- 呼叫 `Initialize` 兩次會記錄警告且不做事。
- 不論有幾個 key，每個實例每幀只 Tick 一次。實例依綁定順序 Tick（multicast delegate）。與其他 MonoBehaviour 的相對順序沒有設定（沒有 execution order 屬性）。

---

## 5. 主要 API

所有成員都是 `CizaEntry.Entry` 上的靜態成員，`Initialize` 之後 Host 可安全呼叫。

### 綁定

```csharp
Entry.Initialize();
Entry.Bind(new Foo());                         // key: Foo (the compile-time type)
Entry.Bind<IFoo>(new Foo());                   // key: IFoo
Entry.Bind<IFoo, Foo>(new Foo());              // key: IFoo
Entry.BindAndSelf<IFoo, Foo>(new Foo());       // keys: IFoo, Foo
Entry.BindInheritances(new Foo());             // keys: all interfaces + direct base class
Entry.BindInheritancesAndSelf(new Foo());      // keys: the above + Foo
```

`BindInheritances*` 會略過四個進入點介面與 `System.Object`。它的 key 來自泛型參數 `TInstance`，不是執行期型別，所以要用具體類別呼叫（`new Foo()` 或 `Foo` 型別的變數），不要用介面型別的變數。

### 解析與檢視

| API | 回傳 |
| --- | --- |
| `bool TryResolve<TKey>(out TKey obj)` | 綁定在 key `TKey` 的實例 |
| `bool TryGetInstanceType(Type key, out Type instanceType)` | 綁定在 `key` 的執行期型別 |
| `bool TryGetKeys(Type instanceType, out Type[] keys)` | 實例的所有 key |
| `bool TryGetEntryPoints(Type instanceType, out Type[] entryPoints)` | 它實作的進入點介面；沒有時回傳 `false` |
| `bool IsInitialized` | Entry 是否已就緒 |
| `Type[] InstanceTypes`、`Type[] Keys` | 快照；`Initialize` 之前為 `null` |

### 移除

```csharp
Entry.RemoveKey(typeof(IFoo));       // remove one key; the instance is removed when its last key goes
Entry.RemoveInstance(typeof(IFoo));  // remove the instance behind this key and all its keys
Entry.RemoveAllInstances();
```

移除實例會取消它的 Tick 訂閱並呼叫 `IReleasable.Release()`。`Entry` 上只有非泛型的 `Type` 多載。

### 事件

本插件沒有公開事件。

---

## 6. 存讀檔

This plugin does not expose a host-facing save/load/export/import path.

---

## 7. 製作資料

無。沒有 ScriptableObject、Prefab 或 `CreateAssetMenu`。`[Entry]` GameObject 由程式建立；不要在場景中放一個。

---

## 8. 慣例

- key 是 `Type`；沒有字串 id。`Bind(obj)` 的 key 是泛型參數，所以透過介面型別的變數綁定會得到介面 key。
- 所有綁定的型別都必須是參考型別（`where T : class`）。
- Log 訊息以 `[Entry::<Method>]` 或 `[EntryContainer::<Method>]` 開頭；除錯時搜尋它們。

---

## 9. 不要直接呼叫

| 不要 | 原因 | 改用 |
| --- | --- | --- |
| `new EntryContainer()` | 為了測試而公開；另建的 container 不會被 Unity Tick，`Entry` 與 Editor 視窗也看不到 | `Entry` |
| `EntryContainer.Tick` / `FixedTick` / `LateTick` | 由 `[Entry]` GameObject 呼叫 | 實作 `ITickable` 等 |
| 銷毀或停用 `[Entry]` | 會觸發 `Entry.Release()` 並丟棄所有實例 | `Entry.Release()` |

---

## 10. 已知限制

- Editor 視窗的「Disposable」欄檢查的是 `IDisposable`，它從來不是進入點，所以永遠顯示 `x`。`IReleasable` 沒有對應欄位。
- 同一類別的兩個實例不能同時綁定（第 2 節）。
- 同一幀先呼叫 `Release()` 再呼叫 `Initialize()`，可能連新的 Entry 也一起被釋放。*推測：* `Release` 用 `Object.Destroy`（延遲執行）銷毀舊 GameObject，而它的 `OnDisable` 仍會呼叫 `Entry.Release()`。見 `Troubleshooting.md`。
