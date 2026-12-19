# Hugos Hypnosterapi – website project

A small static website built with [Hugo](https://gohugo.io). Every page is a plain text (Markdown) file. Hugo turns them into ordinary HTML files that you upload to one.com. No database, nothing to update or hack.

Built and tested with Hugo 0.168 (extended). Any version from 0.146 upwards should work.

## 1. Install Hugo (once)

Download Hugo (the "extended" edition) from <https://gohugo.io/installation/> and follow the instructions for Windows, Mac or Linux. Check with `hugo version`.

## 2. Edit text and see the result

Open a terminal in this folder and run:

```
hugo server
```

Open <http://localhost:1313> in a browser. The page updates every time you save a file.

**To change text:** open the file in `content/` (for example `content/om_mig.md`) in any text editor (VS Code, Notepad++, TextEdit in plain-text mode) and change the text. Save.

Markdown cheat sheet:

| You write | You get |
|---|---|
| `## Heading` | a section heading (the page title is added automatically) |
| `**bold**` | **bold** |
| `[link text](https://example.com)` | a link |
| `[link text](/kontakt/)` | a link to another page on this site |
| `- item` on separate lines | a bullet list |
| blank line | new paragraph |
| two spaces at end of line | line break inside a paragraph |

## 3. Add a new page

1. Copy an existing file in `content/` and rename it, e.g. `content/min-nya-sida.md`
   (or run `hugo new content min-nya-sida.md`).
2. Change the lines between the `---` marks at the top:

   ```
   ---
   title: "Min nya sida"        # page heading and browser title
   description: "En mening som visas i Google."
   ---
   ```
3. Write the text below the second `---`.
4. To show the page in the menu, add it to `hugo.toml` (see section 4).

The page's web address is the file name: `min-nya-sida.md` becomes `hugoshypnosterapi.se/min-nya-sida/`. Use only lowercase letters, digits, `-` and `_` in file names. A page that is not in the menu can still be reached by its address.

## 4. The menu, submenus, colors and menu images

The whole menu is defined in `hugo.toml`, in the part headed "MENYNS INNEHÅLL OCH ORDNING". Each `[[menus.main]]` block is one menu item:

```
[[menus.main]]
  name = "Om mig"            # text shown in the menu
  pageRef = "/om_mig"        # the page it leads to (file name in content/, without .md)
  weight = 20                # order: lowest number first
```

**Current menu:** Start, Om mig, Min terapimetod (with a submenu), Inspelningar Online, Kontakt, Priser och bokningsregler.

**Submenu.** "Min terapimetod" has `identifier = "terapimetod"`. Every item with `parent = "terapimetod"` appears in its dropdown: Vad är hypnos, Hypnosterapi, Behandlingsupplägg, Frågor och svar, Fallbeskrivningar, Regressionsterapi. Any other main item can get a submenu the same way: give it an `identifier`, then add items with `parent` set to that identifier. On a computer the submenu opens when you point at or click the item. On a phone it is shown as an open list inside the menu.

**A main item without `pageRef`** (like "Min terapimetod") leads nowhere and only opens its submenu. Add a `pageRef` if it should also link to a page.

**Colors.** The menu and the submenu have separate color settings in `hugo.toml`:

```
[params.meny]            # main menu
  bakgrund  = "#235552"  # background
  text      = "#ffffff"  # text
  markering = "#2f6f6a"  # highlight when pointing at an item and for the current page
  hojd      = "3rem"     # height of each menu item

[params.undermeny]       # submenu (same settings, except height)
  bakgrund  = "#fffdf9"
  text      = "#235552"
  markering = "#e1eeeb"
```

Colors can be written as `#rrggbb`, `rgb(35, 85, 82)` or a color name such as `white`.

**Image on a main menu item.** Save the image in `static/images/` (for example `meny-om-mig.png`). In `hugo.toml`, remove the `#` in front of the two lines under that menu item:

```
  [menus.main.params]
    image = "/images/meny-om-mig.png"
```

The image appears to the left of the text. Its height is limited to the height of the menu item (set with `hojd`), and the width follows the picture's proportions. Small icons and logos work best. If the file is missing, the item is simply shown without an image.

**Names.** "Inspelningar Online" is the menu text. The page itself keeps the heading "Avslappningar och meditation online" and the old address `/LyssnaNu/`. Change the heading in `content/LyssnaNu.md` if you want it to match.

## 5. Images and audio

The images from the old site could not be copied automatically, so **you need to add them**. Until you do, the pages simply show without images.

Download them from the one.com file manager (folder `onewebmedia`) or from the old site, rename them as below, and put them in `static/images/`:

| Old file name | Save as | Used on |
|---|---|---|
| `Banner.png` | `static/images/banner.png` | top of every page (optional – a text title is shown if the file is missing) |
| `IMG_2605.JPG` | `static/images/start.jpg` | Start |
| `Hugo 2020 beskuren 2.jpg` | `static/images/hugo.jpg` | Om mig |
| `1 klar.png`, `2 klar grön.png`, `3 klar.png` | `static/images/steg-1.png`, `steg-2.png`, `steg-3.png` | Hypnosterapi |
| `20230819_085822 - Copy (2).jpg` | `static/images/lokal.jpg` | Kontakt |

The four audio files go in `static/ljud/`:

| Old file name | Save as |
|---|---|
| `Hypnos, djupavslappning.mp3` | `static/ljud/djupavslappning.mp3` |
| `Läkande meditation, utan äkta minnen.mp3` | `static/ljud/lakande-meditation.mp3` |
| `Läkande meditation kort, utan äkta minnen.mp3` | `static/ljud/lakande-meditation-kort.mp3` |
| `Jagstärkande Avslappning.mp3` | `static/ljud/jagstarkande-avslappning.mp3` |

**Using images in a page:**

```
![Description of the picture](/images/hugo.jpg)
![Description of the picture](/images/hugo.jpg "höger")
```

The word in quotes after the address sets the placement: `"höger"` (right, text wraps around it), `"vänster"` (left), `"mitten"` (centred). Without it, the image is placed in the text flow. Please replace the placeholder descriptions ("Foto", "Illustration 1" etc.) with a short description of what each image shows, as screen readers read them aloud.

Tip: shrink large photos to about 1200 pixels wide before adding them, so pages load fast on mobile.

**Buttons** like "Läs mer" and "Kontakta mig" are written as:

```
{{< knapp "/kontakt/" "Kontakta mig" >}}
{{< knapp "/kontakt/" "Kontakta mig" "sekundar" >}}    (lighter button)
```

## 6. Contact details and footer

Address, phone, e-mail and Facebook link shown in the footer are in `hugo.toml` under `[params]`. The Kontakt page has its own copy in `content/kontakt.md`, so change both if something changes.

## 7. Publish to one.com

```
hugo --minify
```

This creates a folder called `public/`. Upload **everything inside** `public/` to the web root of your one.com site (use the one.com file manager, or FileZilla with the FTP details from your one.com control panel). Overwrite the old files.

Before the first upload, make a backup of the old site (download the existing files) and check the new site with `hugo server`. The old pages, such as `hugoshypnosterapi.se/om_mig`, keep the same addresses.

### Optional: automatic upload

`.github/workflows/deploy.yml` can build and upload the site to one.com automatically whenever you save a change in a GitHub repository. It is untested and needs setup: create a (free) GitHub repository with this project, then add three repository secrets `FTP_SERVER`, `FTP_USERNAME` and `FTP_PASSWORD` from your one.com FTP details. If you don't want this, delete the `.github` folder.

## Folder overview

```
content/        the pages (Markdown)         <- you edit these
static/images/  pictures                     <- you add these
static/ljud/    audio files                  <- you add these
static/css/style.css   colours, fonts, layout (mobile and desktop)
layouts/        page templates (header, menu, footer)
hugo.toml       site settings, menu, menu colors and contact details
```
