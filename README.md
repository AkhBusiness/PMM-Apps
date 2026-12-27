# P&MM App Group

Windows apps for media. **MM** apps are for video and audio, **PM** apps are for pictures.

| App | What it does | Status |
|---|---|---|
| [MMGrab](https://github.com/AkhBusiness/MMGrab) | Download media from a link | 0.9.1 |
| MMViewer | Play video and audio | Planned |
| [MMBasicStudio](https://github.com/AkhBusiness/MMBasicStudio) | Convert, cut and merge video and audio | 0.4.0 |
| MMStudioPro | Advanced video editing for content creators | Later |
| [PMBasic](https://github.com/AkhBusiness/PMBasic) | Browse, edit and convert pictures | 0.1.0 |
| PMPro | Advanced picture editing | Planned |

## Visual identity

Every app has its own icon and color. Before building an app, find its row here and use it.

| App | Symbol | Color | Bright | Deep |
|---|---|---|---|---|
| MMGrab | Download arrow | Green `#00DF89` | `#24FFC4` | `#00764B` |
| MMViewer | Play sign | Blue `#238AFF` | `#59D7FF` | `#153FD1` |
| MMBasicStudio | Scissors | Orange `#FF8B00` | `#FFDD27` | `#D34200` |
| MMStudioPro | Timeline | Purple `#934AFF` | `#CF92FF` | `#5526C2` |
| PMBasic | Mountains and sun | Cyan `#00D5EB` | `#40FFFF` | `#006995` |
| PMPro | Layers | Pink `#FB469D` | `#FF9ED1` | `#9C0758` |

- **Icon files:** `PMM-Common/brand/<App>/`, which is `common/brand/<App>/` inside an app. Use `<App>.ico` for the app, its setup file and shortcuts, `<App>.svg` inside the window, and `PNG/` for everything else. Don't redraw or recolor them.
- **When an icon changes:** Windows keeps showing the old one on shortcuts until the setup tells it to look again. `common/installer/shortcuts.nsh` does that, so every app's setup must use its `PMM_SHORTCUTS_PAGE`, from the latest `common`. Test it by installing over a version that had another icon and looking at the desktop, the Start menu and the taskbar.
- **Icon background:** `#090D15` in all six.
- **Color in the window:** the layout and fonts come from `common/ui/theme.css`. Each app changes only the accent, in its own CSS after the shared file: Deep with white text in light mode, Bright with `#090D15` text in dark mode.

```css
/* Example: MMViewer */
:root {
  --accent: light-dark(#153FD1, #59D7FF);
  --on-accent: light-dark(#ffffff, #090D15);
}
```

Shared source files are in [PMM-Common](https://github.com/AkhBusiness/PMM-Common).

**New app:** follow [NEW-APP.md](https://github.com/AkhBusiness/PMM-Common/blob/main/NEW-APP.md). **Every app:** read it and the PMM-Common README before the first work of each day.

Get everything: `git clone --recurse-submodules https://github.com/AkhBusiness/PMM-Apps.git`
