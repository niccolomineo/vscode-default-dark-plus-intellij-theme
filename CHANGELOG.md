## v1.6.0

- Stop rendering operators bold: `keyword.operator` inherited the bold of the `keyword` rule, so `=`, `==`, `+`, `=>`, TypeScript's type-annotation `:` and CSS combinators were all bold. The default-foreground rule now resets `fontStyle`, which also un-bolds Java import and package paths; CSS units such as `px` get the same reset through the number rule
- Give Markdown its structure back: headings are orange bold (`#CC7832`) and `**bold**` is actually bold, where `markup.heading` and `markup.bold` were only recolored to the editor foreground and read as body text. List bullets and quote markers now target the scopes the Markdown grammar emits (`punctuation.definition.list.begin.markdown`, `punctuation.definition.quote.begin.markdown`) instead of Dark+'s `beginning.punctuation.*` names, which match nothing: bullets take the intended `#6796E6`, quote markers the comment gray `#808080`
- Color decorators and annotations with Darcula's olive (`#BBB529`) in Python, TypeScript/JavaScript and Java/Groovy, instead of amber, plain text or bold teal
- Color escape sequences such as `\n`, `\t` and `\"` keyword orange (`#CC7832`) instead of string green
- Remove the teal entries for `entity.name.class`, `entity.name.type`, `support.class` and `support.type`: a later amber rule overrode them, so classes and types have always rendered amber (`#FFC66D`), and that stays. The README no longer promises teal types; teal remains on the Java, C# and Groovy type scopes
- Replace leftover Dark+ token colors with the theme's own: CSS values, color literals and Markdown inline code go from `#CE9178` to string green (`#639250`); CSS units, git-rebase SHAs and numeric preprocessor values from `#B5CEA8` to number blue (`#6897BB`); diff `markup.inserted` / `markup.deleted` take the Git decoration colors (`#81B88B` / `#C74E39`); Java import paths go from `#D4D4D4` to the editor foreground (`#BEBEBE`); the bare `storage` rule (`#CC3232`) folds into the keyword orange
- Drop the `header` rule (`#000080`, navy on a dark background), the `constant.regexp` rule (no bundled grammar emits it) and the redundant `source.python` entry
- Lift two colors to WCAG AA on the editor background: the purple of `self`, `cls`, keys and `terminal.ansiMagenta` goes from `#9476A5` to `#987BA8` (4.28:1 → 4.55:1), and `terminal.ansiRed` from `#CC3232` to `#D85E5E` (3.23:1 → 4.51:1), so `git status` and test failures stay legible
- Move the last `#252526` surfaces to the card tone (`#242424`): `tab.inactiveBackground` and `peekViewEditor.background`, plus new `peekViewResult.background` and `peekViewTitle.background` so the peek widget is one surface. Remove `menu.background`, so menus fall back to `dropdown.background` (`#303030`) like the other floating widgets, and align `editorSuggestWidget.highlightForeground` with the keyword orange (`#CC7832`, was `#CC6E2F`)
- Redraw the screenshot with the colors the theme actually produces, taken from VS Code's own TextMate engine, and the stock line-number grays; it previously showed teal classes and an amber decorator. The icon's purple code line follows the new purple

## v1.5.8

- Add `editorGroupHeader.connectedTabsBackground` at the card tone (`#242424`) so VSCode 1.141's connected editor tabs actually read as connected: the active tab keeps the editor canvas (`#1E1E1E`) and joins its content, while the strip behind it steps back — previously the strip inherited `editorGroupHeader.tabsBackground` (`#1E1E1E`), so strip, tab and editor were one flat color and only the `#FFFFFF1A` outline marked the active tab. The token only applies to Modern UI's connected tab style, so the classic tab bar is unchanged

## v1.5.7

- Make the icon full-bleed: the squircle now touches all four edges of the 512×512 canvas instead of sitting inside a 40 px transparent margin, so the extension no longer renders visibly smaller than its neighbours in the Extensions view and on the Marketplace
- Drop the outer drop shadow, which is what the margin existed for, and lighten the body ramp to `#585858 → #383838 → #282828` so the lower edge still separates from the dark chrome now that nothing sits behind it
- Scale the code lines with the tile so they keep occupying half its width, and return `icon.png` to 512×512 — the 1024×1024 export of v1.5.6 tripled the asset for no visible gain

## v1.5.6

- Redraw the extension icon as an Apple-style squircle — a rounded rectangle with superelliptic corners replaces the circle the old asset inherited from its vector-editor export, which also carried the geometry as opaque transform matrices rather than plain coordinates
- Relight the icon from above: a vertical gradient and a specular sheen replace the off-centre radial fill, an inner bevel runs from white at the top edge to black at the bottom, and a soft drop shadow lifts the shape off both light and dark backgrounds
- Recolor the icon's code lines with the theme's own token colors — `#CC7832` keywords, `#639250` strings, `#FFC66D` functions, `#6897BB` numbers, `#9476A5` properties and `#BEBEBE` editor foreground — in place of approximations that matched no scope in the theme
- Ship `icon.png` at 1024×1024 rather than 512×512, so the Marketplace and the Extensions view have a source large enough for every display density
- Add the icon to the top of the README, ahead of the title, so it is the first image in the file and gets picked up as the product image instead of the screenshot

## v1.5.5

- Add `surface.background`, `surface.border` and `surface.foreground`, the tokens VSCode 1.133 uses to paint the framed "card" containers — they override `sideBar.border` with `!important`, so the card edge that the whole v1.5.x chrome is built around was being drawn by their defaults rather than by the theme
- Add `sideBar.foreground`, which was unset despite being the default source for both `surface.foreground` and `sideBarSectionHeader.foreground`
- Migrate `editorIndentGuide.background` and `editorIndentGuide.activeBackground` to the `background1` / `activeBackground1` keys that replaced them, clearing two deprecation warnings
- Give editor tabs an explicit text ramp — `tab.activeForeground`, `tab.hoverForeground`, `tab.inactiveForeground`, `tab.unfocusedActiveForeground` and `tab.unfocusedInactiveForeground` now step through the theme's own tones instead of inheriting translucent-white derivations, and `tab.border` uses the card edge so tab separators are visible at all
- Cover the `statusBarItem.*` interaction states — hover, active and compact-hover now use the same raise the toolbar already uses, and `prominentBackground` replaces a default of black at 50% opacity that read as a near-black blob on the theme's dark status bar rather than as emphasis
- Add `statusBar.border` so the status bar has the same card edge as the title bar, side bar, panel and activity bar, and point `statusBar.focusBorder` / `statusBarItem.focusBorder` at the accent instead of plain white
- Tint the debugging status bar with the Darcula keyword orange (`#CC7832`) and dark text, replacing the slightly duller stock `#CC6633`

## v1.5.4

- Color Python's `cls` with the same purple as `self` — both the usage and the parameter scope were missing, so a classmethod's first argument fell back to the default foreground
- Refresh the screenshot, which still showed the pre-v1.5.0 chrome: the card tone is now `#242424` throughout with `#FFFFFF1A` edges, types use the correct `#4EC9B0`, and the activity bar's selected item shows the theme's own pill instead of an invented accent bar
- Drop the macOS title bar note from the README

## v1.5.3

- Clear `activityBarTop.activeBorder` so the selected view icon in a side bar tab strip is marked by the active pill alone, instead of carrying a redundant accent underline on top of it — this also matches what Modern UI already forces on the secondary side bar, where the same underline is hardcoded to transparent
- Set `sideBarActivityBarTop.border` explicitly to `#FFFFFF1A` so the edge under the tab strip uses the card idiom shared by `sideBar.border`, `panel.border` and `titleBar.border`, rather than inheriting the lighter `sideBarSectionHeader.border`

## v1.5.2

- Align `sideBarTitle.foreground` with `activityBarTop.foreground` so a side bar view icon hovers the same color whether it's the only pinned view (title mode) or one of several (Modern UI's own tab strip mode)

## v1.5.1

- Align the title bar to the card tone (`#242424`) so it matches the status bar, activity bar, sidebar and panel instead of the editor canvas
- Add `commandCenter.*` colors so the Command Center pill reads as an elevated element rather than inheriting the title bar background
- Add `activityBarTop.*` colors, which are the ones VS Code actually uses when `workbench.activityBar.location` is `top` or `bottom` — previously only `activityBar.*` was covered, leaving that layout unthemed
- Add `activityBar.activeBackground` so the selected composite-bar tab pill no longer depends on the `list.inactiveSelectionBackground` fallback
- Add `toolbar.hoverBackground` and `toolbar.activeBackground` so toolbar icons share the same hover and active tones as the composite-bar tabs instead of the lighter translucent defaults
- Add `panelTitle.*` colors so the Terminal / Problems / Output tabs use the theme palette and accent for their hover and active states, instead of the brighter `#E7E7E7` default
- Document in the README that on macOS the `titleBar.*` and `commandCenter.*` colors only apply with the custom title bar style

## v1.5.0

- Adapt to VSCode 1.129 "Modern UI": harmonize sidebar, activity bar, panel and status bar to a single card tone (`#242424`) so floating cards read as one coherent set against the editor canvas
- Add `activityBar.border` and `panel.border` for clean card edges and rounded corners
- Add `install-local` package script to build and install the extension locally in one step

## v1.4.0

- Expand workbench UI coverage (title bar, tabs, lists, inputs, widgets, scrollbars, editor diagnostics, Git decorations, 16 ANSI terminal colors)
- Manifest hygiene: migrate to `@vscode/vsce` dev dependency, drop committed `__metadata`, bump `engines.vscode`, add `keywords`, `license`, `homepage`, `bugs` and package scripts
- Add MIT `LICENSE`, expand README, add CI publish workflow

## v1.3.3

- Restore bold on more of the Darcula keyword-orange (`#CC7832`) scopes — with this release all 14 of them render bold: `keyword`, `keyword.control`, `constant.language`, `storage.type`, `storage.modifier`, `meta.preprocessor`, `meta.diff.header`, the `new`, `sizeof`, cast and expression operators, Python's logical operators, and PHP's `<?php` / `?>` tags

## v1.3.2

- Add styling fixes

## v1.3.1

- Add styling fixes

## v1.3.0

- Move some tokens to a different color
- Reorganize `tokenColors` by setting: each color or font style is declared once, in a single rule listing every scope that uses it, so bold is applied by its own `fontStyle` rule rather than alongside a color

## v1.2.0

- Rename the theme from **Nights Theme** to **Default Dark+ IntelliJ Theme**, and the GitHub repository from `vscode-nights-theme` to `vscode-default-dark-plus-intellij-theme`
- Revamp the icon into a round tile with a grey radial gradient and rows of colored code strokes

## v1.1.7

- Set `statusBar.noFolderBackground` and `statusBar.noFolderForeground`, so the status bar keeps the theme's colors when no folder is open instead of switching to VSCode's stock purple (`#68217A`)

## v1.1.6

- Change the icon

## v1.1.5

- Add styling fixes

## v1.1.4

- Make the side bar panels' style consistent

## v1.1.3

- Add styling fixes

## v1.1.2

- First release
