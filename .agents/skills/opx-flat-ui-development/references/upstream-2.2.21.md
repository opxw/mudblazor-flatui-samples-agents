# NuGet 2.2.21 consumer baseline

NuGet.org repository signature verified on 2026-12-14.

- Nupkg SHA-256: `3A745F79B5174E09B369436D1081DD11EC52A5798EA7A155C9A9ECF4C2F20834`
- DLL SHA-256: `A2A4CA0DDE5802E67F40570907072517134C3AB0E930648C4FD7794C1EF336BE`
- CSS SHA-256: `F06829D55D731E4F328903BC49D9DB753CF6F1B6FB9E88B6FAA35FC34B5D4ABB`
- Repository commit in package metadata: `926169bf008244311a7c7ca189b7acfd789744e4`
- The readable and minified JavaScript, theme bootstrap, browser bootstrap, and grouped-grid scrollbar module hashes match 2.2.19.

Package dependencies are MudBlazor 9.15.0, ASP.NET Core Components Authorization/Web 10.0.16, HtmlSanitizer 11.0.88, and Markdig 1.6.0.

## Horizontal navigation

`OpxFlatUi:Display:HorizontalBrandInAppBar` is off by default. Enable it for a desktop Horizontal shell with a supplied `FlatAppShell.HorizontalBrand` to move the brand into the AppBar and page context into the navigation row. Keep placement package-owned.

The package selects placement from the effective navigation mode and viewport. Responsive drawer and Bottom navigation retain their existing placement. The consumer defaults keep this option disabled. For desktop and mobile grid rules, see [the 2.2.19 grid contract](upstream-2.2.19.md).
