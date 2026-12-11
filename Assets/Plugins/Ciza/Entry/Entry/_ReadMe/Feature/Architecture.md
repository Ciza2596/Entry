# Entry Architecture

> 狀態：Draft。標「推測」的地方待作者確認。
> 套件：`com.ciza.entry`
> 讀者：Maintainer。Host 的用法見 `../Usage.md`。

## 1. 套件組成

| 資料夾 | asmdef | 根 namespace | 引用 | 平台 |
| --- | --- | --- | --- | --- |
| `Entry/Entry/Script/Runtime` | `Entry`（`autoReferenced: true`） | `CizaEntry` | 無 | 全部 |
| `Entry/Entry/Script/Editor` | `Entry.Editor` | `CizaEntry.Editor` | `Entry` | Editor |
| `Entry.Test/Entry.Test/Script`（套件 `com.ciza.entrytest`） | `Entry.Test` | （全域 namespace） | `Entry` | Editor |
| `Entry.Example/Example` | 無（編譯進 `Assembly-CSharp`） | `CizaEntry.Example1` | — | — |

路徑相對於 `Assets/Plugins/Ciza/`。

- **依賴方向**：`Entry.Editor`、`Entry.Test` 與 Example 依賴 `Entry`。`Entry` 除了 UnityEngine 不引用任何東西，且必須維持如此（`_Index.md` 寫的是 `依賴：無。`）。
- `Entry.Example/` 沒有 `package.json`，所以不是 UPM 套件。

## 2. 目錄分層

```text
Script/Runtime/
  Entry/
    Entry.cs            static facade; owns one EntryContainer and one EntryMono
    EntryMono.cs        internal MonoBehaviour; forwards FixedUpdate/Update/LateUpdate/OnDisable
  EntryContainer/
    EntryContainer.cs   key -> instance maps, key validation, tick delegates, release
    InstanceData.cs     internal; one instance, its keys and entry points
    EntryPoint/         IFixedTickable, ITickable, ILateTickable, IReleasable
Script/Editor/
  EntryEditor.cs        EditorWindow at Tools/Ciza/Entry (IMGUI)
```

*推測*（依資料夾內容）：`Entry/` 放面對 Unity 的那一層；`EntryContainer/` 是沒有 MonoBehaviour 的純 C#，所以不需要場景就能做單元測試（測試直接建構 `EntryContainer`）。

## 3. 組裝方式

沒有 Installer、service map 或 EventHandler。`Entry.Initialize()`：

1. `new EntryContainer()`
2. `new GameObject("[Entry]")`、`DontDestroyOnLoad`、`AddComponent<EntryMono>()`
3. 接上 `EntryMono` 回呼：`Update -> container.Tick`、`FixedUpdate -> container.FixedTick`、`LateUpdate -> container.LateTick`、`OnDisable -> Entry.Release`

每個靜態方法都先以 `CheckIsNotInitialized()` 把關（記錄警告、回傳預設值），再委派給 container。Editor 視窗只讀取 `Entry.InstanceTypes`、`TryGetEntryPoints`、`TryGetKeys`。

## 4. 主要資料流

### 綁定

```text
Entry.Bind*(obj) -> EntryContainer.Bind(keyType, obj) for each key
  -> assert key is in GetCanBeKeys(obj.GetType(), includeSelf)
  -> key already in _instanceTypeMap? warn and return
  -> obj's runtime type not in _instanceDataMap? create InstanceData(entry points)
       and subscribe Tick/FixedTick/LateTick delegates (once per instance)
  -> InstanceData.AddKey(key); _instanceTypeMap[key] = runtime type
```

- `GetCanBeKeys`：所有介面（`Type.GetInterfaces`）扣掉四個進入點，加上直接的 `BaseType`（除非它是 `System.Object`），需要時再加上自己。
- `_instanceDataMap` 以執行期型別為 key，這就是同類別的第二個物件會被丟棄的原因。

### 移除 / 釋放

```text
RemoveKey(key)              -> remove key; if the instance has no keys left -> RemoveInstanceByInstanceType
RemoveInstance(key)         -> RemoveInstanceByInstanceType(map[key])
RemoveInstanceByInstanceType-> unsubscribe ticks -> IReleasable.Release() -> remove all keys and data
Entry.Release()             -> RemoveAllInstances -> clear Update/FixedUpdate callbacks -> Object.Destroy("[Entry]")
```

- `EntryMono.RemoveCallback()` 只清掉 Update 與 FixedUpdate 回呼；LateUpdate 與 OnDisable 回呼會一直保留到 GameObject 被銷毀。
- 各實例的釋放順序依 `Dictionary` 的 key 順序（*推測*：不保證是綁定順序）。

## 5. 擴充點

### 新增進入點介面

1. 在 `Script/Runtime/EntryContainer/EntryPoint/` 下新增介面。
2. 把它加到 `EntryContainer._entryPoints`（讓它被排除在 key 之外，並記錄在 `InstanceData.EntryPoints`）。
3. 若是每幀執行的：新增一個 delegate，並在 `AddFixedTickAndTickAndLateTickHandle` / `RemoveFixedTickAndTickAndLateTickHandle` 中訂閱 / 取消訂閱，在 `EntryMono` 加一個回呼，並在 `Entry.Initialize` 接上。
4. 在 `EntryEditor` 加一個欄位，在 `EntryPointTest` 加一個測試。

### 新增公開 API

先加到 `EntryContainer`，再在 `Entry` 加一個有把關的靜態包裝。container 有 `Entry` 沒公開的泛型 `RemoveKey<T>` / `RemoveInstance<T>`；兩者要刻意保持同步。

## 6. 改動規則

### Breaking change

下列改動要記在 `../Changelog.md` 並標 **Breaking**，附一行遷移方式：

- `Entry`、`EntryContainer` 或進入點介面的公開成員改簽名或被刪除
- 進入點介面新增成員、改名或被取代（如 0.0.7 的 `IDisposable` -> `IReleasable`）
- key 規則改變（`GetCanBeKeys` 接受哪些型別），因為 Host 的綁定可能會解析不到
- `Entry.asmdef` 的 GUID 或名稱改變（Host 的 asmdef 會引用它）
- 選單路徑 `Tools/Ciza/Entry` 改變（對編譯不算 Breaking；要更新 `Usage.md`）

公開 API 改變時，也要更新 repo 的 `README.md` 與 `../Usage.md`。

本 repo 沒有記錄已知的 Host 專案。

## 7. 驗證

- 編譯：`unity command script recompile`，再用 `unity command script recompile_status` 確認結果為 `completed` 或 `up_to_date`（Unity CLI 與 `com.unity.pipeline` 1.0.1 於 2026-12-11 確認）。
- 測試：`unity command test run --mode editor --filter Entry.Test --filter-type Assembly`。
- 測試：`Entry.Test` assembly（只在 Editor、NUnit；在 Test Runner 以 Edit Mode 測試執行）。`EntryContainerTest` 涵蓋綁定 / 解析 / 移除；`EntryPointTest` 涵蓋 Tick 與釋放進入點。
- *推測*（未執行）：`EntryPointTest._03_Disposable` 使用 `IDisposable`，而它自 0.0.7 起已不是進入點，所以 `entryPoints[0]` 應該會拋例外、測試應該會失敗。在相信綠燈結果之前，先修正這個測試（改用 `IReleasable`）。
- Example 場景：`Entry.Example/Example/Example1 HowToUseEntry/Scene/EntryExample.unity`。進入 Play Mode，開啟 `Tools/Ciza/Entry`，確認 `CombatModule`、`DungeonModule` 與 `MemoryModule` 有列出，且進入點與 key 符合預期。預期會有一個 `IDisposable` 的「already registered」警告（`CombatModule` 與 `MemoryModule` 都實作了它）。
- 本 repo 的 Unity 專案（6000.3）必須編譯無錯誤；`package.json` 仍宣告 `"unity": "2022.2"`。
- 已安裝 `com.unity.pipeline`（2026-12-11），可用 `unity-pipeline` skill 編譯與跑測試；具體指令尚未在此 repo 驗證。
