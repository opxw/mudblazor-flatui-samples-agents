# NuGet 2.2.15 consumer baseline

Copyright (c) 2026 opx. All rights reserved.

- Official package: `Opx.MudBlazor.FlatUi` `2.2.15` from NuGet.org.
- NuGet.org repository signature verification passed on 2026-12-07.
- Nupkg SHA-256: `CEA6E51CB818EC9A0969A932EA8B6F493EE092D37678BCF1E4B14C3741E329E0C`.
- Package metadata records repository commit `739b1c5ca4a3cd9a54df9d9325655c949175beef`; the signed payload also contains the later 2.2.15 CSS/API changes visible at source commit `5148d54f31f705cf72c3265be17e4cbe968645e8`.
- DLL SHA-256: `6CEA7D9A03641FA839D2B3D1F85F35A891C4414C794DFD3A5CEB624414A4C757`.
- CSS SHA-256: `767C4BA9912FA36F876B9C71B4EC6D42701AE06C4EFECAEACC61E9C0F62FAC39`.
- Readable JavaScript SHA-256: `F4DBFB7741B03133C8844C5F9370E00106BBDA50BE09C6C00FE5AB646EC1DB0A`.
- Minified JavaScript SHA-256: `41EB96E404B3679352CE450983EF0A8823A0A1C35D791C1C02D76139EFB963A7`.
- Theme bootstrap SHA-256: `F4E7D397584B79AA13E0A362FFFB7A7D3E47C5CAA9FEBDC97F2C694BD2115D82`.
- `grouped-grid-scrollbars.js` remains SHA-256 `68355696CE6FC902DACCADEB467F3C11B8976CBD816816A1C9CE04887767CA93`.
- `browser.js` remains SHA-256 `993E115CEABDFF4B65121CB8075FA8B7B89DE5D0F5A6F2C9BA3B85B8D558DF22`.
- Dependencies remain MudBlazor `9.14.0`, Markdig `1.6.0`, HtmlSanitizer `11.0.26`, and ASP.NET Core Components Authorization/Web `10.0.12`.
- The package contains zero PDB files.

## Data-grid column groups and Excel export

- `FlatDataGrid.ColumnGroups` adds a two-row grouped header. Group spans follow effective visible/preference order, while ungrouped columns span both header rows.
- Built-in XLSX export emits matching merged group headers and child labels. Sorting/filter controls remain UI-only and are not exported.
- Export still uses only host-materialized rows, effective visible columns, localized formatted values, and formula-safe text cells. `OnExport` keeps precedence for server, virtualized, authorized, large, background, or native exports.

## Sticky header and grid-line paint

- Every FlatDataGrid header cell owns an opaque `var(--surface-subtle)` surface.
- Group cells paint both the top edge and the group-to-child seam as inset one-pixel `var(--border)` lines. Do not restore collapsed borders, use `--border-strong`, or add consumer header/border overrides.
- Vertical grid lines include the logical start edge for column index 0 and remain RTL-aware.
- Header height, padding, widths, sort/filter controls, sticky offsets, and the package's single scroll owner remain unchanged.

## Responsive drawer ownership

- `FlatAppShell` is the sole owner of resolved responsive drawer state.
- Use Temporary drawer on responsive viewports and Persistent drawer otherwise. Drawer variant, backdrop, AppBar offset, and main-content offset must follow the same resolved viewport classes.
- Do not restore `DrawerVariant.Responsive`, duplicate CSS breakpoint ownership, or add consumer shell-offset overrides.

## Imported guidance

- Source skill guidance for opaque grouped sticky headers and inset separators was merged additively into the consumer skill.
- Source knowledge and rules for versions 2.2.11 through 2.2.15 were imported into repository knowledge, rules, documentation, audits, and template mirrors.
- Source browser evidence covers canonical Light/Dark sticky-header scrolling. This consumer still requires its own runtime/visual evidence before claiming exact rendering or native behavior.

