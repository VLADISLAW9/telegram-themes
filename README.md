<h1 align="center">Telegram Themes</h1>
<p align="center">Minimalist themes for Telegram on iPhone, iPad and Mac.</p>

![Monochrome Graphite palette illustration showing chat folders, an unread badge and two message bubbles](assets/monochrome-graphite.svg)

<p align="center">
  <strong><a href="themes/monochrome-graphite/Monochrome-Graphite.tgios-theme?raw=true">Download Monochrome Graphite</a></strong> ·
  <a href="#installation">Installation</a> ·
  <a href="themes/monochrome-graphite/README.md">Palette &amp; release notes</a>
</p>

## Monochrome Graphite

A pure black background keeps the chat list and conversations visually connected. Incoming messages use dark gray bubbles, while your replies appear in a lighter graphite. Folder labels and chat titles stay white, and every unread badge uses gray digits on white.

The preview above illustrates the palette. Telegram may still show [personal colors and patterns](https://telegram.org/blog/reply-revolution) in names and quoted replies.

## Claude

Warm graphite, cream text and terracotta accents. The iPhone and Mac versions share the same palette.

![Claude palette showing chat folders, an unread badge and message bubbles](assets/claude.svg)

[Download for iPhone and iPad](themes/claude/Claude.tgios-theme?raw=true) · [Download for Mac](themes/claude/Claude.palette?raw=true) · [Palette and installation](themes/claude/README.md)

## Installation

1. Download the `.tgios-theme` file for your chosen theme to your iPhone or iPad. If GitHub opens the file page, choose **Download raw file**.
2. Open Telegram and send the file to **Saved Messages** as a document.
3. Tap the document to preview the theme.
4. Tap **Apply**.

> **Compatibility** · The `.tgios-theme` file works with Telegram for iOS and iPadOS. Android, Telegram Desktop and Telegram for macOS use different formats.

<details>
<summary>Why does Telegram ask me to enter a theme name?</summary>

The file already contains `name: Monochrome Graphite`. Telegram’s [theme editor](https://github.com/TelegramMessenger/Telegram-iOS/blob/master/submodules/SettingsUI/Sources/Themes/EditThemeController.swift) keeps the current name field when you import a file through **Create Theme**. Open the [document preview](https://github.com/TelegramMessenger/Telegram-iOS/blob/master/submodules/SettingsUI/Sources/Themes/ThemePreviewController.swift) in **Saved Messages** to use the embedded name automatically.

</details>

## Contributing

To add a theme, follow the [contribution guide](CONTRIBUTING.md). The [JSON catalog](catalog.json) lists theme files, versions and color palettes.

## Credits & license

Monochrome Graphite is adapted from [Dark Shell](https://github.com/maximilionus/telegram-dark-shell) by maximilionus. This independent collection is available under the [MIT License](LICENSE). See [attribution](NOTICE.md) for the original copyright notice.
