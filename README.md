# Blue Topaz for MkDocs Material

Port of the [Blue Topaz](https://github.com/PKM-er/Blue-Topaz_Obsidian-css) theme from Obsidian to **MkDocs Material**.

## How to use

1. Copy `extra.css` into your MkDocs project's `docs/` directory.

2. In `mkdocs.yml`, reference it:

   ```yaml
   theme:
     name: material
     palette:
       - scheme: default
         primary: blue
         accent: blue
       - scheme: slate
         primary: blue
         accent: blue

   extra_css:
     - extra.css
   ```

3. Recommended extensions for the full feature set:

   ```yaml
   markdown_extensions:
     - admonition
     - pymdownx.details
     - pymdownx.superfences
     - pymdownx.highlight
     - tables
   ```

## What it covers

| Area | Light mode | Dark mode |
|---|---|---|
| Background | `#ffffff` | `#202020` |
| Sidebar | `#fcfcfc` | `#151515` |
| Header | `#f3f3f3` | `#222222` |
| Accent (links, buttons) | `#2f92e4` | `#2d82cc` |
| Body text | `#0e0e0e` | `#c6c6c6` |
| **Bold** | `#000000`, Bookerly font | `#e7e7e7`, Bookerly font |
| *Italic* | `#099d4e` (green) | `#a4ca8e` (green) |
| Inline code | `#e95d00`, bold | `#d58000`, bold |
| Code blocks | translucent bg, 0.825em | translucent bg, 0.825em |
| Blockquotes | translucent bg + blue left border | translucent bg + blue left border |
| Tables | striped rows, blue tint header | striped rows, blue tint header |
| Headings (h1-h6) | Navy-to-blue gradient | Green to cyan to blue to purple to pink rainbow |
| Admonitions | transparent bg, colored left border | transparent bg, colored left border |

## Font size

The base body size is controlled by `--font-text-size` in the `:root` block (line ~22). Default is `0.8rem` (16px at Material's 125% base). Change it to scale all text proportionally.

## Credits

- Original theme: [Blue Topaz for Obsidian](https://github.com/PKM-er/Blue-Topaz_Obsidian-css) by whyt-byte and the PKMer community (MIT License)
- Ported to MkDocs Material by Jaryn
