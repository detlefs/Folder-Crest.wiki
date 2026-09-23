# User Guide

## Requirements

- macOS 26 Tahoe or later, Apple silicon (arm64 only, no Intel build).
- Optional: the [SF Symbols](https://developer.apple.com/sf-symbols/) app and the [SF Pro fonts](https://developer.apple.com/fonts/) — only needed if you want to drag SF Symbols onto icons.

## Adding a symbol to the icon

Drag one of the following onto the main preview area:

- **Text** — type it into the text field below the preview.
- **Emoji** — type or paste it into the same text field.
- **An SF Symbol** — drag it from the SF Symbols app.
- **An image file** — drag it from Finder.

The symbol appears centered on the folder icon, with a smaller preview of the dropped item shown below the main icon.

## Adjusting the icon

Use the **Icon inspector** to change:

- **Size** — how large the symbol appears on the folder.
- **Offset** — its position relative to the center.
- **Rendering** — *engraved* (cut into the folder's surface, matching macOS's native style) or *original colors* (the symbol/image sits on top of the folder in its own colors).

Folder Crest's own app icon shows both styles side by side — the shield on the left is engraved into the folder, the one on the right keeps its original colors:

![Engraved rendering compared to original colors](app_icon_300.png)

<div align="center">
<img src="app_icon_300.png" width="300" height="300" />
</div>

Use the **Folder Color inspector** to pick a tint for the whole folder. Combining a folder tint with either rendering style gives you results like these:

![Example folders combining tints, SF Symbols, and images in both rendering styles](carousel.png) If you later change the system folder color in System Settings → Appearance → Folder color, folders you already modified keep the color they were given; Folder Crest itself picks up the new system default after a restart or after Reset All.

## Applying the icon

- Drop a folder onto the preview and click **Apply to Folder** to apply the icon to an existing folder.
- Or create a new folder with the icon directly from the app.

## Saving to the library

Press **⌘S** to save the current icon to the sidebar library. Folder Crest stores the *recipe* (symbol, size, offset, rendering, tint) rather than a rendered image, so saved icons always re-render at full resolution — including after future updates that improve rendering quality.

## Language

Folder Crest is localized in English and German; it follows the system language. See [Adding a Localization](https://github.com/detlefs/Folder-Crest/blob/master/docs/LOCALIZATION.md) if you'd like to contribute a translation.
