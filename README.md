# 🖌️ Desktop Vector

**A lightweight, floating vector editor for Windows.**  
Draw, annotate, design diagrams, and create vector artwork in a clean, always-on-top workspace.

**DesktopVector v0.1.1** is the project's second public release, following v0.0. It includes the vector-editing features introduced during the v0.1 development cycle, together with a stability fix for importing SVG linear gradients.

---

<table>
<tr>
<td>
<img src="Media/ver-0-0.jpg" />Figure 1: A snapshot of the app: DesktopVector, version 0.0, while working
</td>
<td>
<img src="Media/ver-0-0-alt.jpg" />Figure 2: Another snapshot of the app: DesktopVector, version 0.0, while working.
</td>
</tr>
<tr>
<td>
<img src="Media/ver-0-1.jpg" alt="Last Light — a coastal lighthouse vector illustration" />Figure 3: A snapshot of the app: DesktopVector, version 0.1.1, while working on the Last Light — a coastal lighthouse vector illustration.
</td>
<td>
<img src="Media/ver-0-1-alt.jpg" alt="Evergreen — a botanical vector study" />Figure 4: Another snapshot of the app: DesktopVector, version 0.1.1, while working on the Evergreen — a botanical vector study.
</td>
</tr>
</table>

---

## ✨ Features

### Drawing and styling

- **Shape tools** — Rectangle, Ellipse, Line, Polygon, Polyline, Text, and Pen paths.
- **Fill and stroke** — Solid colours, linear and radial gradients, pattern fills, and image fills.
- **Stroke styling** — Dash styles, line caps, and endings such as Arrow, Bullet, and Diamond.
- **Selection** — Click selection, Shift-click multi-selection, and rubber-band selection.
- **Object editing** — Move, resize, rotate, and edit Polyline vertices.
- **Grouping** — Group and Ungroup selected objects.
- **Arrange** — Align and distribute objects (Left, Right, Top, Bottom, Center, and Distribute); bring objects forward or send them backward.

### Native path editing

- Create paths with the Pen tool and use Smooth to create smooth paths.
- Select and edit individual path segments.
- Work with **Line**, **Quadratic Bézier**, **Cubic Bézier**, and **Elliptical Arc** segments.
- Move path anchors and Bézier control handles directly on the canvas.
- Adjust elliptical arc radii, axis rotation, Large-Arc, and Sweep flags.
- Convert selected segments between supported segment types.
- Undo and Redo path-editing operations.

### Layers and workspace

- Manage layers: create, rename, delete, reorder, show/hide, and lock.
- Adjust layer opacity.
- Keep the editor window on top of other windows.
- Toggle the grid and configure the canvas background.
- Minimize the editor to the system tray; open the tray menu with either left-click or right-click, then choose Show or Exit.
- Use the custom title bar and resize grip to manage the floating workspace.

### Canvas and export

- **Default canvas** — HD (1280 × 720).
- **Custom canvas size** — Set the document's width and height independently of the application window.
- **Native project files** — Save and reopen `.dvector` projects, including their canvas dimensions.
- **SVG** — Import and export supported vector elements and native path geometry.
- **PNG** — Export with a transparent background, the current canvas background, or white.
- **JPG** — Export with the current canvas background or white.
- **Custom raster dimensions** — Scale the complete canvas to the exact target width and height using independent horizontal and vertical scaling. Export does not crop the artwork or preserve the original aspect ratio automatically.

> **SVG compatibility note:** DesktopVector supports selected SVG elements, fills, and path geometry. It does not claim complete support for every feature in the SVG specification.

### Help and usability

- Built-in **User Guide** and **About** dialog.
- Application and system-tray icon.
- Undo and Redo, with document changes tracked for saving.

---

## 🆕 What's improved in v0.1.1

- **SVG linear-gradient import stability** — Improved gradient brush construction for horizontal and vertical linear gradients.
- **Safer rendering fallback** — Degenerate or invalid gradient inputs are handled more safely to avoid interrupting canvas rendering.
- **Build correction** — Fixed C# variable-scope errors in the gradient rendering implementation.

All features listed above remain part of v0.1.1; this update builds on the feature set introduced during v0.1 development.

---

## ⬇️ Download

### DesktopVector v0.1.1 — Windows x64

[**Download DesktopVector v0.1.1**](https://github.com/ostad-ai/DesktopVector/releases/tag/v0.1.1)

Download `DesktopVector.exe` from the **Assets** section of the release. The application is distributed as a single, self-contained Windows x64 executable; a separate .NET installation is not intended to be required.

### Run

1. Download `DesktopVector.exe` from the release page.
2. Double-click `DesktopVector.exe` to launch the application.

No installer is required.

---

## 🖱️ How to Use

| Action | How |
|---|---|
| **Move the window** | Drag the title bar |
| **Resize the window** | Drag the bottom-right resize grip |
| **Hide to tray** | Click the ✕ button |
| **Open the tray menu** | Left-click or right-click the system-tray icon |
| **Show the main window** | Choose **Show** from the tray menu, or double-click the tray icon |
| **Exit the application** | Choose **Exit** from the tray menu |
| **Select a tool** | Click a button in the toolbar |
| **Draw a shape** | Use the selected tool on the canvas |
| **Select shapes** | Click a shape or drag a selection rectangle |
| **Add to selection** | Hold `Shift` while clicking |
| **Move a selected shape** | Drag the shape |
| **Resize a selected shape** | Drag a blue handle |
| **Rotate a selected shape** | Drag the green rotation handle or use `Ctrl` + drag |
| **Edit a Polyline** | Drag a red vertex; double-click a segment to insert a point |
| **Select a path segment** | Click the segment |
| **Edit a path anchor or control** | Drag the square anchor or round Bézier handle |
| **Convert a path segment** | Right-click the selected segment and choose a supported segment type |

---

## ⌨️ Keyboard Shortcuts

| Keys | Action |
|---|---|
| `Ctrl+Z` | Undo |
| `Ctrl+Y` | Redo |
| `Arrow keys` | Nudge selected shapes |
| `Delete` | Delete selected shape(s) |
| `Ctrl+G` | Group selected shapes |
| `Ctrl+Shift+G` | Ungroup selected group |
| `Ctrl+C` | Copy selected shapes |
| `Ctrl+Shift+C` | Copy shapes (shape-level) |
| `Ctrl+Shift+V` | Paste shapes (shape-level) |
| `Ctrl+D` | Duplicate selected shapes |
| `Ctrl+N` | New Canvas |
| `Ctrl+O` | Open project |
| `Ctrl+S` | Save project |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+W` | Close current document |
| `Ctrl` + `+` / `-` | Zoom in / out |
| `Ctrl` + Mouse Wheel | Zoom in / out |
| `Enter` (text editing) | Commit text |
| `Escape` (text editing) | Cancel text input |

---

## ⭐ Show Your Support

If you find **DesktopVector** useful, please consider giving the project a ⭐ on GitHub. Your support is appreciated!

---

## License

See the [MIT License](LICENSE) for license terms.
