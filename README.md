# ICit - a browser viewer-extractor for Ifc
ICit (i see it!) — drop an IFC, OBJ, STL, PLY, or glTF file onto the page and your building model loads instantly, no install, no internet, no data leaving your machine.

Built for building professinals working on small to medium sized projects — select elements by IFC class, export Psets and data/quantities to CSV for cost planning and compliance review, render shadow studies at up to 4K.

Single HTML file, runs offline from a USB stick or a locked-down government computer via file://. No server, no login, no subscription.

FOSS stack: three.js (MIT) + web-ifc (MPL-2.0). Built and maintained by Nigel with ENORMOUS help from Claude!

note: Enormous means Claude did most of the work and Nigel did 'bugger all' (that means not much:) )

## New in v0.10 (icit_v0.10.html)

v0.10 is built on the Edges version (icit_v0.9_edges.html). The two v0.9 files are unchanged.

**Two IFC files together.** Pick two IFC files in 📂 Open (or drop both on the page), or use ➕ Add to put a second file beside the one already open. The usual pair is Bonsai's building IFC and LightDraft's IFC. Each file gets a row at the top of the Model Tree with a Source badge (Bonsai, LD or the file name: click it to change), an eye to show or hide the whole file, and ✕ to close it. Click a file's name to select everything in it. Tree items carry a small B or LD tag.

**Source column in the CSV.** Every CSV export now starts with a Source column (Bonsai, LD, or the file name). ExpressID is the element's number inside its own file, and quantities use each file's own units. Source is guessed from the file's header (LightDraft, or Bonsai / IfcOpenShell) or a name ending in .ld.ifc.

**⟳ Watch: reload when a file changes** (Chrome and Edge only, because other browsers can't keep hold of a file):

| Menu item | What it does |
|---|---|
| Watch files… | Pick one or more IFC files (Ctrl+click for two). Each one reloads about a second after it is saved. |
| Watch folder… | Pick a folder. With one or two IFC files they are all watched; with more, you tick which ones. |
| Watch again: … | Reopens the files you watched last time (Chrome asks once to allow reading them). |
| Stop watching | Keeps the files open but stops reloading them. |

A reload keeps the camera, section planes, colour mode, X-ray and Edges as they are. Selected and hidden elements are found again by their GlobalId, so they survive a save even when the express IDs change. If a new copy can't be read (for example, it is still being written), ICit keeps showing the last good copy and tries again on the next change.

**Feeds from a web address or from LightDraft.** `icit_v0.10.html?bonsai=URL&ld=URL` (or `?ifc=URL`, repeat for more files) opens and watches files served by any local web server; changes are spotted from the Last-Modified, ETag or Content-Length headers. When LightDraft serves ICit from its page server, ICit asks LightDraft for its files with `ld.call("icit_files")`, which answers `[{id, name, source, stamp, url?}]`, and reads each one from `url` or as base64 from `ld.call("icit_file", id)`. A new `stamp` means "reload me". The LightDraft side of this is not built yet.

**ICit — Keyboard Shortcuts**

it is not by accident that many of these will look familiar to Blender Users

**Navigation**
| Key | Action |
|---|---|
| `F` | Fit model to screen |
| `Alt+Z` | X-ray mode — see through model |

**Shadows**
| Key | Action |
|---|---|
| `R` | Enter shadow mode (1024px live preview) |
| `R` *(in shadow mode)* | High-quality render at selected resolution → clipboard |

**Selection**
| Key | Action |
|---|---|
| `Click` | Select single element |
| `Ctrl+Click` | Add or remove element from selection |
| `Shift+Click` | Range select within same IFC class in tree |
| `A` | Select all visible — press again to deselect all |
| `Ctrl+I` | Invert selection |
| `L` | Select all elements of same IFC class as current selection |

**Visibility**
| Key | Action |
|---|---|
| `H` | Hide selected elements |
| `Shift+H` | Isolate selected — hide everything else |
| `Alt+H` | Unhide all — restore full model visibility |

**Search**
| Key | Action |
|---|---|
| `Ctrl+F` | Focus search box |
| `Escape` | Clear search and restore tree |
