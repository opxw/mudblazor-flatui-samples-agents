# NuGet 2.2.24 consumer baseline

The NuGet.org repository signature was verified. MudBlazor remains at 9.15.0, Blazor Components Authorization/Web at 10.0.16, HtmlSanitizer at 11.0.88, and Markdig at 1.6.0.

- Nupkg SHA-256: `215E5BF36BE81C4B0DDA963C93CDE74C62F6FA05EAB566B8DEFF227DCA617B77`
- DLL SHA-256: `8BCF55287F768B0DF1D202C7756BA1F7018C217A0D7901B2C67A04BEB3264107`
- CSS SHA-256: `F119F0384EBB8958431BF49E83A3305BCE7E79C0927A7527C079806C8A78FB43`
- Theme bootstrap SHA-256: `83B75A300AE0EFC0A1537BFD7CB9C3C0D9CDF7841C5C7D20E5A96E616D0C4E00`
- Readable JavaScript SHA-256: `05D796CEBBD7A750040796943D5F09580F83298314570483FB7F8387D4CFD693`
- Minified JavaScript SHA-256: `C9B339B39C9D0CB2A28A5AAF890EB947778850577CD87EB6C293667A957302EC`
- Repository commit in package metadata: `926169bf008244311a7c7ca189b7acfd789744e4`
- Browser bootstrap and grouped-grid scrollbar module match 2.2.21.

## Theme and attribution

Keep the original package theme bootstrap before styles. Let the package preserve the requested Light, Dark, or Auto mode across Blazor enhanced navigation and resolve Auto from system preference. Avoid consumer scripts that reapply theme on focus or navigation.

2.2.22 avoids duplicate theme work on refocus while preserving actual Auto system-theme changes. 2.2.24 restores document theme attributes during enhanced navigation and applies the resolved theme to newly mounted surfaces.

For a server-rendered Web host, render `<FlatPoweredBy />` once as the first child of `<body>`, before `RootStartupGate`. Verify exactly one fixed `<!-- Powered by opx (github.com/opxw) -->` comment in the initial HTML on multiple routes. MAUI hosts retain their existing attribution paths.

See [the 2.2.21 shell guidance](upstream-2.2.21.md) and [the 2.2.19 grid guidance](upstream-2.2.19.md).
