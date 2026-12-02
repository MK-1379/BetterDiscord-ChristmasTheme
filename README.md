# XmasTheme — BetterDiscord Theme

A cozy Christmas theme for Discord: pine-green backgrounds, red and gold accents, falling snow and a string of twinkling lights across the top of the window.

*Un tema navideño para Discord: fondos verde pino, acentos rojo y dorado, nieve cayendo y una guirnalda de luces. (Instrucciones en español más abajo.)*

![Preview](assets/preview.png)

## Features

- Pine-green color palette that works with Discord's dark and light modes
- Red and gold accents for buttons, mentions, links and scrollbars
- Two layers of falling snow (GPU-friendly, animated with `transform`)
- Twinkling string lights at the top of the window
- Respects your system's **reduce motion** setting
- Easy to customize through CSS variables

## Installation

1. Install [BetterDiscord](https://betterdiscord.app).
2. Download [`XmasTheme.theme.css`](XmasTheme.theme.css) (open it and click **Download raw file**).
3. In Discord, go to **User Settings → BetterDiscord → Themes → Open Themes Folder**.
4. Move the file into that folder.
5. Enable **XmasTheme** in the themes list.

## Customization

Open **User Settings → BetterDiscord → Custom CSS** and paste any of these variables, changing the values you want. Your changes will survive theme updates.

```css
:root {
  --xmas-rojo: #d62839;            /* main accent */
  --xmas-dorado: #f2c14e;          /* links and mentions */
  --xmas-pino-700: #132c1f;        /* chat background */

  --xmas-nieve-opacidad: 0.8;      /* snow: 0 = off */
  --xmas-luces-opacidad: 1;        /* lights: 0 = off */
  --xmas-luces-alto: 12px;         /* lights height */
  --xmas-animacion: running;       /* paused = no animation, best performance */
}
```

| Variable | Default | What it does |
| --- | --- | --- |
| `--xmas-pino-900` … `--xmas-pino-500` | greens | Backgrounds, from darkest to lightest |
| `--xmas-rojo` / `--xmas-rojo-osc` | `#d62839` / `#a81e2c` | Buttons, selection, scrollbars |
| `--xmas-dorado` | `#f2c14e` | Links and mentions |
| `--xmas-nieve` / `--xmas-escarcha` | `#f4f7f5` / `#b9cbbf` | Main and secondary text |
| `--xmas-nieve-opacidad` | `0.8` | Snow opacity (`0` hides it) |
| `--xmas-luces-opacidad` | `1` | Lights opacity (`0` hides them) |
| `--xmas-animacion` | `running` | `paused` stops every animation |

---

## Español

### Instalación

1. Instala [BetterDiscord](https://betterdiscord.app).
2. Descarga [`XmasTheme.theme.css`](XmasTheme.theme.css) (abrelo y pulsa **Download raw file**).
3. En Discord: **Ajustes de usuario → BetterDiscord → Temas → Abrir carpeta de temas**.
4. Mueve el archivo a esa carpeta y activa **XmasTheme**.

### Personalización

Pega las variables de arriba en **BetterDiscord → CSS personalizado** y cambia los valores. Pon `0` en la opacidad de la nieve o las luces para desactivarlas, o `paused` en `--xmas-animacion` para que todo quede quieto.

## License

[MIT](LICENSE) © MK-1379