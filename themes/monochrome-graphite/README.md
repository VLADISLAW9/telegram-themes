# Monochrome Graphite

A dark theme for Telegram on iPhone and iPad, based on Telegram’s built-in `night` theme.

**[Download theme](Monochrome-Graphite.tgios-theme?raw=true)** · [Installation guide](../../README.md#installation)

## Palette

| Element | Color |
| --- | --- |
| Chat background | `#000000` |
| Incoming bubbles | `#191919` |
| Outgoing bubbles | `#303030` |
| Message text, folder labels and chat titles | `#FFFFFF` |
| Unread badges | `#FFFFFF` |
| Badge digits | `#606060` |

## Implementation notes

Bubble colors stay solid with animation disabled. Each bubble uses identical color stops in `bgList`, with matching `bg` and `gradientBg` values for older clients.

The `.tgios-theme` file includes `name: Monochrome Graphite`. Apply it from **Saved Messages** to keep that name automatically.

The theme structure and settings were checked against the Telegram iOS source. Some details may vary with the app version, Liquid Glass effects and individual account colors.

## Release notes

**1.0.0** · Initial release with a black background, graphite bubbles, white labels and uniform white unread badges with gray digits.
