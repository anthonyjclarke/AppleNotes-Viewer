# Apple Notes Viewer – User Guide

Apple Notes Viewer is a small web app that runs on your own machine and lets you browse and search an export of your
Apple Notes. The export comes from Konstantin Zaremski's
[`apple-notes-exporter`](https://github.com/kzaremski/apple-notes-exporter), which reads the Notes database on a Mac and
writes one HTML file per note. The viewer indexes that folder and gives you the familiar three columns: folders and tags
on the left, the note list in the middle and the note itself on the right.

Nothing leaves your computer. The server only listens on `127.0.0.1`, there are no accounts, and the only thing it
saves is the path to your notes folder.

This guide covers version 3.1.0, which I test against exporter v2.2.0. The screenshots use a set of made-up demo notes.

![The main window with a note open](images/screens/note_open.png)

---

## What Runs Where

The Mac does the exporting and the viewing. A Windows PC can only view, because the exporter needs Apple Notes and macOS
to read the database.

| Task                               | Mac                              | Windows                          |
|:-----------------------------------|:---------------------------------|:---------------------------------|
| Export notes from Apple Notes      | Yes, with `apple-notes-exporter` | No                               |
| Browse, search and filter          | Yes                              | Yes                              |
| View images and PDFs               | Yes                              | Yes                              |
| **Sync** and **Full Re-export**    | Yes                              | No, copy the folder from the Mac |
| Remove a note from the export      | Yes                              | Yes                              |
| Start the app                      | `Launch Notes.command`           | `Launch Notes.bat`               |

---

## Setting Up on a Mac

You need macOS 11 Big Sur or later for the exporter, Python 3.9 or later (already on any recent Mac) and
`apple-notes-exporter` v2.1 or later.

### Install the Exporter

Download the latest zip from the
[exporter's releases page](https://github.com/kzaremski/apple-notes-exporter/releases/latest), then move the app into
Applications and link its command-line tool so Terminal can find it:

```bash
unzip AppleNotesExporter_v*.zip
mv "Apple Notes Exporter.app" /Applications/
sudo ln -sf \
  "/Applications/Apple Notes Exporter.app/Contents/SharedSupport/notes-export" \
  /usr/local/bin/notes-export
```

The exporter needs **Full Disk Access** to read the Notes database. Turn it on for your Terminal app in System
Settings > Privacy & Security > Full Disk Access, then restart Terminal. From v2.2.0 the exporter can update itself
from inside the app, and the link above keeps working afterwards.

### Run the First Export

Pick a plain local folder for the export. Don't use one that Dropbox, iCloud Drive, OneDrive, Google Drive or Syncthing
manages, because a sync service will happily carry deletions from another machine into it.

```bash
notes-export export --format html --incremental --include-deleted --output ~/Documents/AppleNotes
```

Both flags matter. `--incremental` writes the manifest that makes every later sync quick. `--include-deleted` keeps
your Recently Deleted notes in the export, and from exporter v2.2.0 a run without it removes them from the folder. A
large library can take several minutes the first time.

### Get the Viewer and Start It

```bash
git clone https://github.com/anthonyjclarke/AppleNotes-Viewer.git
```

Double-click `Launch Notes.command` in Finder. Terminal opens, the server starts and your browser goes to
`http://127.0.0.1:8765`. Close the Terminal window when you want to stop it.

The first time, you land on the Notes Folder page. Click **Browse…**, find the folder you exported to (the one that
holds `iCloud/` and `On My Mac/`, not the folders inside it) and click **Save & Index Notes**. A progress bar runs while
the notes are indexed and the viewer opens when it finishes.

![The Notes Folder page on first launch, Mac](images/screens/first_run_settings.png)

---

## Setting Up on Windows

Windows needs Python 3.9 or later from [python.org](https://www.python.org/downloads/). Tick **Add Python to PATH**
during the install, or the launcher won't find it.

1. Export on a Mac, following the steps above.
2. Copy the whole export folder to the PC, by USB drive, network share or whatever suits. Keep the folder structure
   exactly as it is, for example `C:\Users\You\Documents\AppleNotes`.
3. Download the viewer from [GitHub](https://github.com/anthonyjclarke/AppleNotes-Viewer), either with `git clone` or
   as a zip.
4. Double-click `Launch Notes.bat`. If SmartScreen complains, choose **More info** and then **Run anyway**. A console
   window opens and your browser goes to `http://127.0.0.1:8765`. Closing the console window stops the server.

On first launch you get the same Notes Folder page, with a Windows-style path as the hint. Paste the path from
Explorer's address bar or use **Browse…**, then click **Save & Index Notes**.

![The Notes Folder page on Windows](images/screens/settings_windows.png)

From there the viewer looks and behaves the same as it does on the Mac.

![The viewer running in Windows mode](images/screens/windows_main.png)

---

## Finding Your Way Around

![The main window before a note is selected](images/screens/main_window.png)

| Area                   | What it does                                                                    |
|:-----------------------|:--------------------------------------------------------------------------------|
| Sidebar header         | **i** opens About, the gear opens Settings, the switch flips light and dark     |
| All Notes and folders  | One entry per Apple Notes folder, grouped by account, with a note count         |
| Filters                | **Has Attachments** narrows the list to notes that have an attachments folder   |
| Tags                   | Every `#hashtag` found in your notes, as clickable pills                        |
| Sidebar footer         | When you last synced, the **Log** button, **Sync** and **Full Re-export**       |
| Note list              | Search box, note count, sort toggle, then the notes grouped by year             |
| Content pane           | The note, with its last-edited date across the top                              |

Click a note to read it. Each row in the list shows the title, the size of the exported file, the date it was last
edited and the first couple of lines. A paperclip in front of the title means the note has attachments. You can drag
either divider to resize the columns, and the widths are remembered.

The **Date** button at the top of the list switches between newest-edited first and largest first. Sizes of 1 MB or more
are shown in amber and 5 MB or more in red, which is handy for finding the notes that are bloating the export.

### Keyboard Shortcuts

| Key                              | Action                                               |
|:---------------------------------|:-----------------------------------------------------|
| `/`, or `Cmd+F` (`Ctrl+F`)       | Jump to the search box                               |
| Up and Down arrows               | Open the previous or next note in the list           |
| `Esc`                            | Close a PDF or image, or clear the search and tag    |

---

## Searching and Filtering

Type in the search box and the list narrows as you go. Search covers titles and the note text (the first 8 KB of each
note), and matches are highlighted in the list.

![Searching for a word across all notes](images/screens/search.png)

If you have a folder selected, the search stays inside it, and a pill appears under the search box to widen it to all
notes.

Click a tag pill to see only the notes carrying that tag, and **All Tags** to go back. Tags, folders, the attachment
filter and search all combine, so you can ask for notes tagged `#recipe` in one folder that mention a particular word.

![Filtering by the #recipe tag](images/screens/tag_filter.png)

![The Has Attachments filter switched on](images/screens/attachment_filter.png)

---

## Images and PDFs

Pictures appear in the note where they sat in Apple Notes. Click one to see it full screen, and press `Esc` or click
again to close it.

PDF attachments are shown inside the note, so you can read them without leaving the page. Both Safari and Chrome display
them with their own PDF controls.

![A PDF attachment displayed inside the note](images/screens/pdf_inline.png)

---

## Recently Deleted Notes

Notes sitting in Apple Notes' Recently Deleted folder are still exported, and the viewer marks them clearly: a red pill
in the list, a muted title, and a warning across the top of the note. Apple Notes removes them for good after 30 days,
and until then you can restore them from Recently Deleted in Apple Notes itself.

![A Recently Deleted note with its badge and warning](images/screens/recently_deleted.png)

---

## Light and Dark Mode

The switch next to the gear flips between light and dark. Your choice is remembered.

![Dark mode](images/screens/dark_mode.png)

---

## Keeping Notes Up to Date on a Mac

Click **Sync** in the sidebar footer. The viewer runs the exporter for you, picks up only the notes that are new or have
changed, tidies up attachments a note no longer uses and re-indexes. A window shows the exporter's output while it runs.

![A sync in progress](images/screens/sync_live.png)

When it finishes, the same window becomes the Sync Report, with one card for each stage.

![The Sync Report after a sync](images/screens/sync_report.png)

| Card                          | What it tells you                                                               |
|:------------------------------|:--------------------------------------------------------------------------------|
| Export                        | How long the exporter took and how much it had to say                           |
| Attachment cleanup            | Attachment files removed because the note stopped using them                    |
| Re-index                      | How many notes the viewer now knows about                                       |
| Removed by the exporter       | Notes you permanently deleted in Apple Notes, already removed from the folder   |
| Deleted from Apple Notes      | Deleted notes whose files are still on disk, with **Remove** buttons            |
| Stale HTML files on disk      | Only after a Full Re-export: old copies left behind when notes moved            |

Click **Done** to go back to your notes. The **Log** button in the footer reopens the last sync's full output whenever
you want it.

iCloud has to have delivered a change to this Mac before a sync can see it, because the exporter reads the local Notes
database and never talks to iCloud itself.

### Full Re-export

**Full Re-export** wipes the exporter's manifest and exports everything again. It takes a good deal longer, and it's the
one to use when notes have moved between folders in Apple Notes (most often into Recently Deleted) and still show in
their old place. It asks you to confirm first.

---

## Keeping Notes Up to Date on Windows

There's no sync on Windows. If you click **Sync**, the viewer says so and tells you what to do instead.

![Sync on Windows explains that the export happens on the Mac](images/screens/windows_sync.png)

To refresh the notes on the PC, sync on the Mac, then copy the export folder across again, replacing the old one. The
viewer re-indexes the next time you start it. To re-index without restarting, open Settings with the gear icon and click
**Save & Index Notes**.

---

## Removing a Note From the Export

Move the mouse over the date bar at the top of an open note and a bin icon appears. Click it, then confirm with
**Remove**. This deletes the note's HTML file and its attachments folder from the export. It never touches Apple Notes.

If the note still exists in Apple Notes, the next sync on the Mac exports it again and it comes back. Removal only
sticks for notes that are already gone from Apple Notes.

---

## Settings and About

The gear icon opens the Notes Folder page again, showing the folder currently in use. Change it and click **Save & Index
Notes**, or click **Back** to leave it as it is.

![The Notes Folder page with a folder already chosen](images/screens/settings_mac.png)

The **i** button opens the About panel, with the version number, a short how-to and the credits.

![The About panel](images/screens/about_panel.png)

---

## When Something Goes Wrong

| What you see                                   | What to do                                                             |
|:-----------------------------------------------|:-----------------------------------------------------------------------|
| "notes-export binary not found" on Sync        | Install the exporter and create the `/usr/local/bin` link shown above  |
| Sync fails straight away after updating        | Check the exporter is v2.1 or later: `notes-export --version`          |
| The exporter can't read any notes              | Give your Terminal app Full Disk Access and restart it                 |
| "Python not found" on Windows                  | Reinstall Python with **Add Python to PATH** ticked                    |
| The folder page says the folder isn't found    | The path has moved or was mistyped: browse to it again                 |
| Notes moved in Apple Notes still show in place | Run **Full Re-export**                                                 |
| Note counts have roughly doubled               | See "Filename scheme" in the project `README.md`                       |
| The page won't load                            | The launcher window was closed: start it again                         |

The project's `README.md` goes further into how dates are handled, how deletions flow through and what the Sync Report's
warnings mean.
