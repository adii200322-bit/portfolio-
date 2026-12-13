# Aditya Jayarajan: portfolio website

This is a single-page website with no build step and no frameworks. Everything is in `index.html`, with the photos in the `img/` folder. To preview it, open `index.html` in a browser.

```
index.html               the whole site: design, content and code
img/aditya.jpg           profile photo
img/proj/                project photos and CAD images
img/cert/                certificate scans
files/cad/               downloadable CAD files (PDF drawings, STEP, SLDPRT…)
Aditya_Jayarajan_CV.pdf  used by the "Download CV" buttons
```

## 1. Changing text

Near the top of `index.html` there is a block that starts with

```html
<script type="application/json" id="content">
```

**All the text on the site comes from this block.** Edit the words between the quotes and save. You don't need to touch anything else.

Rules for editing this block (it's JSON):
- Keep the quotes: `"title": "My new title"`
- Separate items with commas, but **leave no comma after the last item** in a list or `{ }` block.
- If you need a quote inside a sentence, use ’ or write `\"`.
- If the page goes blank after an edit, paste the block into https://jsonlint.com and it will point to the mistake.

| What you want to change | Key in the content block |
|---|---|
| Name, role, intro line, "open to…" badge | `name`, `role`, `line`, `status` |
| Hero stickers and the four number tiles | `stickers`, `stats` |
| Scrolling skills strip | `marquee` |
| Jobs | `experience` |
| CAD gallery | `cad` |
| Skill groups and languages | `skills`, `languages` (`p` = bar length, 0–100) |
| Degrees | `education` |
| Certificates | `certs` |
| Email, phone, LinkedIn | `contact` |

## 2. Adding a photo

1. Put the image in `img/proj/` (or `img/cert/`). Use a JPG under about 300 KB, with a short lowercase name and no spaces, e.g. `img/proj/new-gripper.jpg`.
2. Refer to it by that path anywhere in the content block.

## 3. Adding a project

Copy one whole `{ … }` entry in `projects`, paste it after the last one (with a comma between them), and change:

- `id`: a short name with no spaces, e.g. `"robot-arm"`. It becomes the page link `#robot-arm`.
- `color`: one of `coral`, `mint`, `blue`, `lilac`, `sun`. These are just labels for the five accent colours in the palette.
- `tag`, `badge`, `date`, `title`, `short`, `cover`, `role`, `tools`
- `story`: the project page itself, as a list of blocks, top to bottom:

```json
{"t": "p", "x": "A paragraph of text."},
{"t": "h", "x": "A heading"},
{"t": "list", "items": ["First point", "Second point"]},
{"t": "img", "src": "img/proj/photo.jpg", "cap": "Caption", "r": 1.5},
{"t": "row", "imgs": [
  {"src": "img/proj/a.jpg", "cap": "Left photo", "r": 0.75},
  {"src": "img/proj/b.jpg", "cap": "Right photo", "r": 1.33}
]}
```

`r` is the photo's width divided by its height (e.g. 1200 × 900 → 1.33). It keeps photos in a row lined up at the same height.

## 4. Adding a certificate

Add an entry to `certs`:

```json
{"cat": "Technical", "t": "Course name", "by": "Issuer", "d": "Jan 2027",
 "img": "img/cert/new.jpg", "s": "Two or three lines shown when you hover over the card."}
```

`cat` sets the filter button the certificate appears under. A new category name creates a new filter button automatically.

## 4b. Adding a CAD design (with downloadable files)

Each CAD design gets its own page, like a project, with photos, key details and download buttons.

1. Put the preview images (a screenshot or render of the model, a photo of the part) in `img/proj/`.
2. Put the files people can download (PDF drawing, STEP, SLDPRT, STL…) in `files/cad/`, e.g. `files/cad/Gripper_Bracket.pdf`. Use names without spaces.
3. Add an entry to the `cad` list in the content block:

```json
{
  "id": "gripper-bracket",
  "h": "Gripper mounting bracket",
  "tool": "SolidWorks",
  "img": "img/proj/bracket-render.jpg",
  "note": "One-line description shown on the card.",
  "project": "sma-grappler",
  "specs": [
    {"k": "Size", "v": "60 × 40 × 5 mm"},
    {"k": "Material", "v": "Aluminium 6061"}
  ],
  "story": [
    {"t": "p", "x": "What the part does and how you designed it."},
    {"t": "img", "src": "img/proj/bracket-render.jpg", "cap": "Render", "r": 1.5},
    {"t": "row", "imgs": [
      {"src": "img/proj/bracket-drawing.jpg", "cap": "Drawing", "r": 1.41},
      {"src": "img/proj/bracket-photo.jpg", "cap": "Printed part", "r": 0.75}
    ]}
  ],
  "files": [
    {"name": "Bracket drawing", "href": "files/cad/Gripper_Bracket.pdf", "type": "PDF", "size": "120 KB"},
    {"name": "Bracket 3D model", "href": "files/cad/Gripper_Bracket.step", "type": "STEP", "size": "850 KB"}
  ]
}
```

- `id` becomes the page link (`#cad-gripper-bracket`).
- `project` is optional; it links the design to a project page (use that project's `id`).
- `files` can be empty (`[]`). The Files section only appears when there is at least one file.
- A website can't preview .SLDPRT or .STEP files, so always add a screenshot or render as the `img`.

## 5. Adding a whole new section (no coding)

Fill in the `sections` list at the end of the content block. Each entry becomes a new section on the page, placed before Contact, with its own menu link:

```json
"sections": [
  {
    "id": "volunteering",
    "title": "Volunteering",
    "nav": "Volunteering",
    "intro": "Optional sentence under the heading.",
    "items": [
      {"title": "NSS Volunteer", "meta": "2022 – 23", "text": "What I did.",
       "img": "img/cert/nss-road.jpg", "link": "https://…", "linkText": "Read more"}
    ]
  }
]
```

Each item needs only a `title`; `meta`, `text`, `img` and `link` are optional.

## 6. Changing colours

In the first `<style>` block, find the line that starts with `--d0:`. It holds the whole palette:

- `--d0` darkest (text), `--d1` dark (hero), `--l` lightest (backgrounds)
- `--pri` main button colour, `--hl` highlight colour
- `--a1` … `--a5` the five accent colours, and `--o1` … `--o5` the text colour used on each of them

Change the hex codes and every colour on the site updates.

## 7. Bigger changes

The design (CSS) is in the `<style>` blocks, and the code that builds each section is in the `<script>` at the bottom. Each section is one clearly named piece (`projects`, `exp`, `cad`, `skills`, `edu`, `certs`, `contact`). To reorder sections, change the order in this line:

```js
homeEl.innerHTML = navHTML + hero + projects + exp + cad + skills + edu + certs + extra + contact + foot;
```

## 8. Publishing changes

If the site is hosted on GitHub Pages, Netlify or Vercel, edit the files in the repository (or upload the changed files) and the live site updates within a minute or two.
