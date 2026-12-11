# Entry Troubleshooting

> 狀態：Done
> 套件：`com.ciza.entry`

以下症狀是讀原始碼推導出來的，不是來自 Host 的 Bug 回報。

## Console 出現「Entry is not initialized.」，什麼都綁不上也解析不到

- 原因：`Entry` 的呼叫發生在 `Entry.Initialize()` 之前，或在 `Entry.Release()` 之後（包括結束程式 / 離開 Play Mode 時的自動釋放）。
- 修正：啟動時呼叫一次 `Entry.Initialize()`，要在任何 `Bind` 或 `TryResolve` 之前（例如第一個場景的 `Awake`）。

## 物件被移除時 `Dispose()` 從沒被呼叫

- 原因：自 0.0.7 起釋放進入點是 `IReleasable.Release()`，`IDisposable` 會被忽略。
- 修正：實作 `CizaEntry.IReleasable`。

## 出現「Key: ... is already registered」警告，且用該 key 解析不到物件

- 原因：每個 key 型別只對應一個實例。常見情況是對兩個共用同一介面（例如 `IDisposable`）的類別呼叫 `BindInheritancesAndSelf`（Example 場景中 `CombatModule` 與 `MemoryModule` 就是這樣）：第二個類別的共用 key 被略過。如果物件的每個 key 都衝突，該物件不會被綁定，也不會收到 Tick。
- 修正：用明確的 key 綁定（`Bind<TKey>` / `BindAndSelf<TKey, TInstance>`），或把共用介面從 key 集合中拿掉。

## 同一類別的第二個實例解析出來是第一個

- 原因：實例以具體類別儲存。綁定同類別的另一個物件時，會把 key 加到既有實例上，並丟棄新物件，不會有警告。
- 修正：Entry 中每個類別只能有一個實例。用一個容器類別包起來，或使用不同的類別。

## `Entry.Remove<T>()` / `RemoveKey<T>()` / `RemoveInstance<T>()` 編譯不過

- 原因：靜態的 `Entry` 只有 `RemoveKey(Type)`、`RemoveInstance(Type)` 與 `RemoveAllInstances()`。泛型版本只存在於 `EntryContainer`（舊版 `README.md` 把它們寫在 `Entry` 上）。
- 修正：`Entry.RemoveInstance(typeof(T))`。

## Assertion「Key: ... is already removed.」之後 `RemoveInstance` 拋出例外

- 原因：用未綁定的 key 呼叫 `RemoveInstance`。*推測：* assertion 記錄 log 後，查詢以 `null` 型別執行，`Dictionary` 拋出 `ArgumentNullException`。
- 修正：先檢查 `Entry.TryGetInstanceType(key, out _)`。

## 重新初始化後 Entry 馬上被釋放

- 原因（*推測*）：`Release()` 用延遲執行的 `Object.Destroy` 銷毀 `[Entry]` GameObject，而它的 `OnDisable` 仍會呼叫 `Entry.Release()`。如果 `Initialize()` 在同一幀執行，這個遲來的呼叫會把新的 Entry 釋放掉。
- 修正：不要在同一幀 `Release()` 又 `Initialize()`；兩者之間等一幀。
