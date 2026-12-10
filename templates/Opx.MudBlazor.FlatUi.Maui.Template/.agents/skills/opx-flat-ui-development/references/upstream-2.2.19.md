# NuGet 2.2.19 consumer baseline

The NuGet.org package repository signature was verified on 2026-12-10. The package contains zero PDB files. MudBlazor remains at 9.14.0 and ASP.NET Components Authorization/Web at 10.0.12.

- Nupkg SHA-256: `D11D78AF0228B21ADAC9CE5007C1D48019FFF05B019E275322AB30DC29A7536F`
- DLL SHA-256: `956F6B8DC1B7972D405123ABCCF8BEC2040D4269F850B0212681A1041B2FB818`
- CSS SHA-256: `30A067EBA134C731BDA36513AF1326861D7DE0F1DA06543FE749CC979EB59071`
- Repository commit in package metadata: `fef094746b3f43bb5ae11381671fa60363db63fd`
- The readable and minified JavaScript, theme bootstrap, browser bootstrap, and grouped-grid scrollbar module hashes remain unchanged from 2.2.17.

## Desktop virtualization

- Opt in through `FlatDataGrid<TItem>.VirtualItemsProvider` for large result sets. The host returns up to the requested count starting at the requested index, plus the total filtered count. Apply sort and filters before taking the window, enforce authorization and tenant scope, and honor cancellation.
- Keep `VirtualItemSize` consistent across data rows, any custom row template, and the loading placeholders. Use the built-in static placeholders or the explicit `VirtualLoadingContent` slot. The defaults are eight overscan rows and a maximum window of 100 items.
- Header sort and column filters refresh automatically. External search changes call `RefreshVirtualDataAsync()`. Share the query with a host-owned responsive presentation. Keep the package scroller as the desktop scroll owner.
- Use paged mode for text wrapping and automatic row height. Virtualized export requires a host callback (`OnExport`) to export the authorized result set.
- Typed paging options and grid state support page sizes from 1 to 1000. Retain the package normalization and configure the actual choices according to the host query and rendering budget.

## Browser column selection

Bind `ColumnSelectionGridKey` and `ColumnSelectionUserId` to stable identifiers, and `ColumnSelectionTenantId` when applicable. Clear the active user ID on sign-out. The package owns the column dialog and restores visibility scoped to the user, tenant, grid, and browser profile. Host-hidden columns stay hidden. Enforce access to sensitive fields in the host and share query state between desktop and mobile.
