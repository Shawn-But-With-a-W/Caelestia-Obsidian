# Obsidian Caelestia

A dynamic Obsidian theme for [Caelestia dots](https://github.com/caelestia-dots) using the user template system.

## Installation

1. Clone this repository or download all files
2. Place `obsidian.template.css` in `~/.config/caelestia/templates/`
3. Place the `Caelestia` folder in your vault's theme folder, usually located at `[insert-path-to-your-vault]/.obsidian/themes`
4. Change your wallpaper or switch between light/dark mode or reload the shell for the theme to be generated in `~/.local/state/caelestia/theme/` 
5. Create a symlink `theme.css` in the valut's theme folder which points to the generated theme. Assuming that your working directory is `~/.local/state/caelestia/theme/`:

```
ln -s ~/.local/state/caelestia/theme/obsidian.template.css theme.css
```

6. In Obsidian Settings > Appearance > Themes, select "Caelestia" in the dropdown
7. (optional) If you intend on using light theme at all, in Obsidian Settings > Appearance > Base Color Scheme, select "Adapt to system"

## Tips and Tricks

- Obsidian seems to require a restart upon regenerating the color scheme
- The "accent color" setting does absolutely nothing for this theme
