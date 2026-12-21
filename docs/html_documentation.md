# Apple Notes Viewer – Maintaining the Documentation

The handbook, `docs/APPLE_NOTES_VIEWER.html`, is one self-contained page generated from the Markdown in this folder. It
uses the same generator as the handbooks in my C64 reconstruction repos. `build_docs.mjs` and the vendored libraries are
copied unchanged; the template and stylesheet differ in four lines, because the originals describe a game and keep
screenshot pixels square.

---

## Source of Truth

The Markdown files are the source. `docs/handbook.json` holds the title, the two groups and the reading order. Never
edit the HTML by hand, because the next regeneration overwrites it.

---

## Regeneration

Node.js is the only requirement, and only for building the handbook. The viewer itself still needs nothing but Python.

```bash
node docs/tools/build_docs.mjs
```

`node docs/tools/build_docs.mjs --check` fails if the saved handbook is out of date, and never overwrites it. The
generator stops on a broken link, a missing section anchor or a remote image, so a clean run also means every link
between the chapters resolves.

---

## How the Pictures Are Made

The screenshots in `docs/images/screens/` are 1280 pixels wide and were taken in headless Chrome from the real app,
running against a copy of the demo notes that `make_demo.py` generates, so none of my own notes appear in them. Three
things about them are staged:

| Screenshots                                         | How they were staged                                              |
|:----------------------------------------------------|:------------------------------------------------------------------|
| `sync_live.png`, `sync_report.png`                  | A stand-in script printed exporter-style output for three notes   |
| `settings_windows.png`, `windows_main.png`, `windows_sync.png` | Taken on a Mac with the server told it was running on Windows |
| `recently_deleted.png`, the paperclip icons         | One demo note moved to `Recently Deleted`, two given attachments  |

The Windows pictures therefore show the viewer's Windows behaviour in a Mac browser. They have not been checked on a
real Windows PC for this release.

---

## Chapter Selection and Presentation

`docs/README.md` and `docs/user_guide.md` form the first group, **Using the viewer**. The API reference, architecture
notes, test plan, changelog and this page form **Reference**. To add a chapter, write the Markdown file, add it to a
group in `handbook.json` and regenerate.

---

## Third-Party Renderers

The generator uses Marked 17.0.5 to turn Markdown into HTML, and the page carries Mermaid 10.9.3 for diagrams. Both
are vendored in `docs/tools/vendor/` with their licences, which are also reproduced at the foot of the handbook.
