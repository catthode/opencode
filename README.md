# Catthode for OpenCode / Kilo CLI

> **From CRT to OLED.** Bringing warmth back to a world of cold themes. [cattho.de](https://cattho.de/)

Catthode is a high-contrast, retro-futuristic theme designed for prolonged shell sessions. It blends the crushed blacks of modern OLED displays with the comforting, warm glow of analog tungsten filaments.

Works with both [OpenCode](https://opencode.ai) and [Kilo CLI](https://github.com/Kilo-Org/kilocode).

## Color Palette

### Surface
| Color | Hex | Role |
| :--- | :--- | :--- |
| **Base** | `#000000` | Background |
| **Selection** | `#2d2d2d` | Selected background, Panel |
| **Border** | `#636363` | Borders, separators |

### Phosphor
| Color | Hex | Role |
| :--- | :--- | :--- |
| **Text** | `#ffffff` | Foreground (selected), Query |
| **Variable** | `#e8e8e8` | Foreground (normal) |
| **Label** | `#aeaeae` | Labels, Muted text |

### Glow
| Color | Hex | Role |
| :--- | :--- | :--- |
| **Tan** | `#d9b98c` | Highlights (normal), Header |
| **Gold** | `#ffb86c` | Spinner, Secondary |
| **Amber** | `#ff9e3b` | Highlights (selected), Pointer |
| **Clay** | `#f08d49` | Marker |

### Accents
| Color | Hex | Role |
| :--- | :--- | :--- |
| **Red** | `#ff6b6b` | Error, Keyword, Operator |
| **Green** | `#b9d665` | Success, String, Info |

## Installation

### Kilo CLI (Recommended)

```bash
mkdir -p ~/.config/kilo/themes
cp catthode.json ~/.config/kilo/themes/
```

Then add to your config (`~/.config/kilo/config.json`):

```json
{
  "theme": "catthode"
}
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/themes
cp catthode.json ~/.config/opencode/themes/
```

Then add to your config:

```json
{
  "theme": "catthode"
}
```

### Project-specific Theme

Create a `.opencode/themes` directory in your project:

```bash
mkdir -p .opencode/themes
cp catthode.json .opencode/themes/
```

## Customize

Want to tweak the colors? Edit the `defs` section in `catthode.json` to adjust the base colors, or modify the `theme` section to change how colors are applied to different UI elements.
