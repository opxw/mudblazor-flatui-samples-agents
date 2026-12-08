# Upstream NuGet 2.2.17 consumer baseline

Verified on 2026-12-08 from the public NuGet.org package `Opx.MudBlazor.FlatUi 2.2.17`.

## Provenance

- NuGet repository signature: valid.
- Package SHA-256: `4A458A05D4F8E6AA850125EB57AF0684AE1F6F76C07D5992A0549527572C7D10`.
- Package metadata commit: `ebdfc7eb1b6774be24c5f647c0ddbc686ddd7a0f`.
- Assembly SHA-256: `EF826D1A61B2DCD062D822027269CF5240B7737993E8AC81DD8E59BF2DA6CF11`.
- Stylesheet SHA-256: `440A66124A733C7106F85D62BFBB5FA54CB630BE59D110EF096631BCA3B63D2B`.
- Grouped-grid scrollbar module SHA-256: `68355696CE6FC902DACCADEB467F3C11B8976CBD816816A1C9CE04887767CA93`.
- Readable/minified JavaScript, theme bootstrap, grouped-grid module, and browser bootstrap are unchanged from 2.2.15.
- Package PDB count: zero.
- Dependencies remain MudBlazor 9.14.0, Markdig 1.6.0, HtmlSanitizer 11.0.26, and ASP.NET Components Authorization/Web 10.0.12.

The metadata commit identifies the checked-in 2.2.16 grid-border baseline; the signed payload also contains the published 2.2.17 `FlatAppShell` theme synchronization. Consumer acceptance follows the signed payload, not an assumption from the metadata commit alone.

## Imported behavior

### Deterministic Auto-theme synchronization

`FlatAppShell` applies the normalized requested mode through the package theme bridge after the interactive shell mounts and whenever the requested mode changes. Auto retains its `theme-auto` marker and immediately receives the browser-resolved `theme-dark` or `theme-light` class without requiring Settings to open.

Consumers must not add their own shell theme synchronization, replace package classes, or infer the resolved theme from viewport/device type. Host persistence and the browser/system preference remain the inputs; the package owns class application.

### Chromium-safe grid borders

The package retains the 2.2.16 separated-border table model for sticky `FlatDataGrid` headers. Header surfaces remain opaque, group boundaries use real one-pixel borders, the logical start edge remains RTL-aware, header geometry is unchanged, and the package scroller stays the only scroll owner.

Do not restore collapsed borders, inset-shadow seams, doubled first-column edges, consumer header/border overrides, or a second overflow owner.

## Validation boundary

The official package signature, hashes, restored assets, Web build, and consumer audits prove package identity and static integration. Browser validation must separately prove the initial Auto theme and affected grid paint state. Android/iOS runtime behavior remains unverified until tested on an emulator or device.

