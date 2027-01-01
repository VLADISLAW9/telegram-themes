# Add a theme

1. Create a folder under `themes/` using a short, lowercase name with hyphens.
2. Include the native theme file and a README with a description, palette and installation steps.
3. Set a readable name inside the file. On iOS, use `name: Your Theme Name`.
4. Add an entry to [catalog.json](catalog.json) and link the theme from the main [README](README.md).
5. Optionally add a palette illustration or an anonymized screenshot to `assets/`. Label the image clearly and keep private conversations and photos out of previews.
6. Test the import, selected and unselected folders, normal and muted unread badges, and both incoming and outgoing messages.
7. Credit any upstream theme, identify its license and retain all required copyright notices.

## iOS file format

- Save the file as UTF-8 with the `.tgios-theme` extension.
- Indent each level with two spaces.
- Write colors as `RRGGBB` or `AARRGGBB` without a leading `#`. The first pair in the eight-digit form sets opacity.
- Use numeric keys such as `0`, `1` and `2` for bubble color stops in `bgList`.
- Keep native settings in the theme file. Telegram does not read the collection’s `catalog.json`.
