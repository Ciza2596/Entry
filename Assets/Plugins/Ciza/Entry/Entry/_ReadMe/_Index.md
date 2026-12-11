# Entry

> 狀態：Done
> 套件：`com.ciza.entry`
> Namespace：`CizaEntry`
> Repo：`Ciza2596/Entry`
> 類型：執行期
> 依賴：無。

## 文件

| 文件 | 用途 | 狀態 |
| --- | --- | --- |
| `Usage.md` | 初始化、綁定、解析、移除；可 Tick 的進入點（給 Host） | Done |
| `Feature/Architecture.md` | 結構與改動規則（給維護者） | Draft |
| `Changelog.md` | 版本變更 | Ongoing |
| `Troubleshooting.md` | 症狀 -> 修正 | Done |

## 插件用途

靜態、以型別為 key 的物件註冊表（`Entry`），同時透過 `IFixedTickable`、`ITickable`、`ILateTickable` 讓一般 C# 物件收到 Tick，並在移除時呼叫 `IReleasable.Release()`。

## 何時開 Usage.md

- 透過 `Entry` 綁定、解析或移除物件，或呼叫 `Entry.Initialize` / `Entry.Release`
- 一般 C# 類別需要 `FixedUpdate` / `Update` / `LateUpdate` 回呼或釋放 hook
- 編譯錯誤或 log 出現 `CizaEntry`、`[Entry::` 或 `[EntryContainer::`

## 何時開 Feature/Architecture.md

- 要修改本插件的程式、修插件 Bug、加 API
- 要改進入點介面或 Editor 視窗

## 觸發關鍵字

Entry、bind、resolve、service locator、registry、tick、FixedTick、LateTick、release、DontDestroyOnLoad

## 命名空間關鍵字

`CizaEntry`、`CizaEntry.Editor`

## Installer 關鍵字

`Entry.Initialize`、`Entry.Release`

## Manager / Handler 關鍵字

`Entry`、`ITickable`、`IFixedTickable`、`ILateTickable`、`IReleasable`

## 外部服務關鍵字

無。

## 常見錯誤 / 症狀關鍵字

「Entry is not initialized.」、「Key: ... is already registered」、「Can't use key」、`Dispose` 沒被呼叫、`Entry.Remove<T>` 編譯不過

## 不屬於這裡

- 依賴注入容器（Zenject、VContainer）或一般 MonoBehaviour 生命週期問題
- Entry 以外的 `IDisposable` 處理
