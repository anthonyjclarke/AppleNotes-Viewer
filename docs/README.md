# Apple Notes Viewer – Documentation

Apple Notes Viewer is a local web app for browsing and searching an export of your Apple Notes, on a Mac or a Windows
PC. The export itself comes from [`apple-notes-exporter`](https://github.com/kzaremski/apple-notes-exporter) by
Konstantin Zaremski; this app indexes the folder it writes and puts a three-column reader on top of it.

**[The handbook](APPLE_NOTES_VIEWER.html)** gathers every document below, with the screenshots embedded, into one page
that reads offline in a browser.

---

## Using the Viewer

| Document                     | Covers                                                                         |
|:-----------------------------|:-------------------------------------------------------------------------------|
| [User Guide](user_guide.md)  | Setting up on a Mac and on Windows, finding and reading notes, syncing         |

---

## Reference

| Document                                                | Covers                                                    |
|:--------------------------------------------------------|:----------------------------------------------------------|
| [HTTP API Reference](API.md)                            | Every endpoint the server answers, with response shapes   |
| [Architecture Notes](ARCHITECTURE.md)                   | How indexing, rendering, sync and cleanup work, and why   |
| [User Test Plan](TEST_PLAN.md)                          | The manual checklist I run before a release               |
| [Changelog](../CHANGELOG.md)                            | What changed in each version                              |
| [Maintaining the Documentation](html_documentation.md)  | How the handbook and its screenshots are made             |

The project's top-level `README.md` is the longer reference for installation, dates, deletions and the Sync Report.
