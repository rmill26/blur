<p align="center">
  <img src="docs/banner.svg" alt="Blur" width="100%">
</p>

<p align="center">
  A simple, dark note-taking app for studying on Windows.<br>
  One large sheet where you can write and draw anywhere.
</p>

![A note in Blur with formulas, a drawing and attached PDFs](docs/sheet.png)

## Install

1. Download **[Blur-Setup.exe](https://github.com/rmill26/blur/releases/latest/download/Blur-Setup.exe)** and open it.
2. Windows may show a blue window saying “Windows protected your PC”. Click **More info** and then **Run anyway**. (In German: **Weitere Informationen**, then **Trotzdem ausführen**.)
3. Blur installs itself and opens. You find it in the Start menu and on your desktop.

You need Windows 10 or 11 (64-bit). No administrator rights are needed.

> [!NOTE]
> The warning appears because Blur is a hobby project without a paid signing certificate, so Windows does not know who made it. Your browser may also ask whether you want to keep the file. Only download Blur from this page. If Smart App Control is turned on in Windows 11, it may block Blur completely.

**Updates:** When there is a new version, Blur shows a small notice at the start. Click **Update**, and Blur downloads it and restarts. Nothing is installed without that click. What changed is listed under [Releases](https://github.com/rmill26/blur/releases).

**Uninstall:** Remove Blur in the Windows settings under **Apps**, like any other program. Your notes stay on your PC.

## What Blur can do

- **Write anywhere:** Click a free spot and start writing. Text can be bold, underlined, colored, superscript or subscript.
- **Draw:** Use the pen to draw on the sheet with your mouse. The eraser removes whole strokes, or with **Area** only what is under it.
- **Sizes:** Click the text, pen or eraser tool and set its size with the slider below it. The mouse pointer shows how thick the pen is and what the area eraser covers.
- **Search:** `Ctrl` + `F` finds words in your text and in PDFs.
- **Folders:** Notes live in folders and subfolders, each with its own color. The list on the left can be hidden.
- **Links:** Put a button in a note that jumps to a certain place in any other note, and back again.
- **Right-click:** Everything on the sheet, in an opened file and in the folder list has a menu with what you can do there.
- **View and move:** Look around without changing anything by accident. You can still select and copy text, rename bubbles, and delete with a right-click.
- **Your own keys:** Put every format, tool and color on a key, a combination or an extra mouse button.
- **Everything on your PC:** Your notes are real folders and files. They only reach another device when you use push and pull.

### PDFs and images on the sheet

Drag an image or PDF onto the sheet. You can move and resize the pages of a PDF one by one or together, write next to them and draw on them.

![PDF pages on the sheet with annotations](docs/pdf-on-sheet.png)

### Files beside the note

A file can also sit in the note as a bubble with its own name. One click opens it beside the sheet or in its own window. Drag the dot at its corner to resize it, or select it and use the font size keys.

You can work in the opened file too:

- **Move the page** by dragging an empty spot, or anywhere with the mouse wheel held down.
- **Select text** in a PDF or text file to copy or highlight it. Scanned pages contain no text to select.
- **Write, draw and erase** with the same tools as on the sheet. The eraser also removes highlights.

Your notes are saved with the bubble and are there again the next time you open it. The attached file itself does not change.

![A PDF opened beside the note](docs/file-beside-note.png)

### Search

Press `Ctrl` + `F` or click **Search** to find a word in the open note. Blur looks in:

- your text and the names of bubbles,
- PDF pages on the sheet,
- attached PDFs and text files, and the notes you wrote in them.

`Enter` goes to the next match and opens the attached file if needed. In a file with its own window, the search covers only that file.

Scanned pages and images contain no text to search. PDF pages you put on the sheet before version 0.14 have no searchable text either. Insert the PDF again if you want to search it.

### Links between notes

1. Click the link button at the top, or right-click the spot where the link should be.
2. Open any note and click the place it should lead to, or choose **Whole note**.
3. Give the link a name.

A click on the link takes you there, and **Back** at the bottom returns to where you were. Links keep working when a note is renamed or moved, or when the thing they point to moves on the sheet. If the note is deleted, the link turns grey and you can choose a new target.

### Homepage

**Home** in the top left corner shows all folders and notes at a glance, which GitHub account Blur is connected to, and when you last pushed and pulled on this PC. The button at the same place takes you back. Blur itself always opens with your last note.

![The homepage with all folders and notes](docs/home.png)

### Export and import

**Export** at the top right saves the open note as a file:

- **PDF, one large page:** the page is as large as your note, so everything stays where it is.
- **PDF, A4 pages:** the note is split at empty places where possible. Wide notes are made smaller or split into columns.
- **Blur file:** a single `.blurnote` file with all images and attached files. Open it on another device with **Import**, or drag it onto the sheet.

A PDF gets a white background with darker text colors, or stays dark like in Blur. Attached files appear in it with their name only, without the notes you made in them.

## Keys

These are the defaults. Change them in Blur at the top right under **Keys**.

| Key | Action |
| --- | --- |
| `Ctrl` + `B` | Bold |
| `Alt` + `X` | Underline |
| `Alt` + `H` / `Alt` + `T` | Superscript / subscript |
| `Alt` + `↑` / `Alt` + `↓` | Larger / smaller font |
| `Alt` + mouse wheel | Size of the font, pen or area eraser |
| `Alt` + `1` to `Alt` + `7` | Colors |
| `Alt` + `A` | Write text |
| `Alt` + `S` / `Alt` + `R` | Pen / eraser |
| `Alt` + `V` | View and move |
| `Alt` + `←` | Back after a link |
| `Ctrl` + `F` | Search |
| `Ctrl` + mouse wheel | Zoom |

## Push and pull

**Push** sends your notes to your own private GitHub repo, **Pull** gets them onto another device. This only happens when you click.

1. Click **Push** or **Pull** and then **Sign in with GitHub**. You do this once on each device.
2. Blur shows a short code. Enter it on GitHub and confirm.

Blur then finds your notes repo, or creates a private one called `blur-notes`. Everyone uses their own GitHub account, so nobody else gets to see your notes. The access is stored encrypted on your PC only. To sign out, click **GitHub** at the bottom of the window or **Account** on the homepage. To withdraw the access completely, remove Blur on GitHub under [Settings → Applications](https://github.com/settings/applications).

> [!NOTE]
> This kind of sign-in cannot be limited to a single repo, so GitHub asks you to allow access to all your repos. Blur only uses the one for your notes. If you want to limit the access, create the repo yourself and choose **Use an access token instead**.

If you changed a note on both devices, Blur keeps both versions. Use the same version of Blur on all devices: links made in version 0.10 do not work in older ones.

**Keep only on this device:** Right-click a note or folder to keep it off GitHub. The next push removes it there, and the next pull removes it from your other devices. A small laptop icon marks it. **Sync with GitHub again** in the same menu brings it back. If another device still changes or adds something there, Blur puts it beside your version instead of losing it.

**Clean up GitHub:** GitHub keeps every older version of your notes, including removed ones. To delete them, click **GitHub** at the bottom of the window and then **Clean up GitHub**. Only the current version is left, and this cannot be undone. Afterwards, pull on your other devices before you push from there. Notes you have not pushed yet are kept. GitHub may take a while to free the space, and until then an old version can still be opened by its exact commit ID, but only by people with access to your repo.

## Where your notes are

In `C:\Users\<name>\Blur`, separate from the app. They stay when you update or uninstall Blur.

## Something not working?

Open an [issue](https://github.com/rmill26/blur/issues) and describe what you did and what happened. The homepage in Blur shows which version you have. Issues are public, so do not post private notes there.

This page only holds the finished versions of Blur, not its source code.
