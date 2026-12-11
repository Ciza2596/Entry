# Entry Changelog

> 狀態：Ongoing
> 套件：`com.ciza.entry`
> 新的在上。Breaking change 一定附遷移方式。

## 2026-12-11 (0.0.7)

> 摘要：基準版本，對應 commit `d601f82`。

本 Changelog 的基準點。`package.json` 為 `0.0.7`；執行期程式自 commit `f24b68d`（0.0.7）後沒有變更。之後的 commit 只搬移資料夾與更新 Unity 專案。

- 新增：`_ReadMe/` 文件（`_Index.md`、`Usage.md`、`Troubleshooting.md`、`Feature/Architecture.md`、`Changelog.md`）。
- 給從 0.0.6 或更早版本升級的 Host：0.0.7 有 **Breaking**，釋放進入點從 `IDisposable.Dispose()` 改為 `CizaEntry.IReleasable.Release()`。`IDisposable` 不再被呼叫，且在 `BindInheritances*` 中被當成一般 key。
  - 遷移：實作 `IReleasable`，把清理程式從 `Dispose()` 移到 `Release()`。
