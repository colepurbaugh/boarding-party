# Boarding Party

Design circuit boards on one 3D workbench, in your browser.

**[Try it live](https://colepurbaugh.github.io/boarding-party/)**. Nothing to install.

There are no separate editors to switch between. Parts sit in trays, the board sits on the mat, and the schematic is a sheet of paper next to it that draws itself as you work. Connect two pads on the board and the wire appears on the paper. Connect them on the paper and the link appears on the board.

## How it works

| To do this | Mouse | Touch |
| --- | --- | --- |
| Add a part or a mount | Drag it out of its tray | Drag it out of its tray |
| Move anything | Double-click it, then drag | Double-tap it, then drag |
| Put a part away | Highlight it, then drop it on a tray | Highlight it, then drop it on a tray |
| Draw a trace | Drag from pad to pad | Drag from pad to pad |
| Turn what you're holding | Right-click | Tap with a second finger |
| Resize the board or the project box | Double-click it, then drag a side or corner | Double-tap it, then drag a side or corner |
| Slide the view | Drag anything that isn't highlighted | Drag anything that isn't highlighted |
| Turn to another page | Click its tab | Tap its tab |
| Settings for anything | Right-click it | Press and hold |
| Look around | Middle-drag, scroll to zoom | Two fingers |

The question mark at the bottom right lists the controls.

- **Trays never run out:** dragging a part out takes a copy.
- **Both sides of the board:** right-click a part to place it on the bottom, or flip the board and drop parts on the side you see.
- **Traces find their way:** a trace goes around what's in the way, and gets thinner if it has to squeeze between pins. Right-click it to choose the thickness yourself.
- **See what you need:** right-click the board to hide parts, silkscreen, solder mask, solder or traces, or to switch between mm and mil.
- **More pages on the clipboard:** the tabs hold the schematic, a BOM of everything on the board, and any schematics or notes you add with the green tab. Right-click a part on a schematic to move it to another one.
- **Power, ground and ports:** right-click a pin or an empty spot on a schematic to add one, and name it anything, such as PI-5V, AGND or D0. The same name is one connection on every schematic. Thin lines on the board show what still needs a trace.
- **Mounting holes:** right-click the board to add or remove them, and right-click a hole for M2, M2.5, M3 or M4. With the board highlighted, dragging a corner hole moves that corner, and it clicks onto the Raspberry Pi's hole below.
- **Line things up:** highlight a part or a pad, and whatever you drag next snaps level with it. With a pad highlighted, grab another part by its pad to line up pad to pad.
- **Ready-made circuits:** one tray holds a 3.3 V buck converter, already laid out. Drag the whole thing onto your board.
- **Pick a manufacturer:** right-click the cardboard box to choose OSH Park, JLCPCB or PCBWay. Anything they can't make turns red, usually with a fix.
- **Use more layers:** right-click a trace to insert a via. Add a second one, then right-click the stretch between them to send it to another layer. Boards can have 2 or 4 copper layers, which you set on the cardboard box. Right-click the board to flip it over, or slide See through to look inside it.
- **Stand the board up:** drag a screw or snap mount onto one of the board's corner holes and the board rises to its height. Right-click a mount to change its length or fill the other holes.
- **Connectors:** one tray holds USB-C, USB-A, USB-B, DC power, audio, Ethernet, serial, BNC and JST connectors, all through-hole. They snap to the edge of the board and stick out far enough to sit flush with the outside of the project box. Right-click one to change how far. Double-click one to see through it and reach its pins.
- **Cables:** a connector on the board has its plug and a couple of inches of cable attached. If the plug runs into something it turns red and says what it hits. Right-click the connector to unplug it.
- **Header pins:** drop one pin or socket on the board, then right-click it to add or take away pins and rows.
- **Box it up:** highlight the board and drag it into the project box, mounts and all. Drag the box's sides to resize it, or right-click it to change its height or color, or fit it to the board. Drag the lid on top, and right-click it to put a name on it. Every connector facing a wall gets a hole, and the hole follows when you move the connector or the board.
- **Raspberry Pi hats:** right-click the Raspberry Pi (5 or 4) and choose Make my board a hat. The board takes the size of a hat, gets the 40-pin socket and sits on the Pi. The Pi comes without mounts, so drag your own onto its holes. Both go in the project box together.
- **3D print the box:** right-click the project box or the floppy disk to export the box and lid as STL files, with the holes cut and the mounts printed as posts.
- **Measure:** the ruler lies on top of whatever you drag it over, millimetres on one edge and inches on the other.
- **Save and export:** right-click the floppy disk to save in your browser or as a file, open a saved board, or export files for manufacturing (Gerber, drill, parts list and placement).
- **Lock it:** right-click the board to lock it together with its schematic.

## Not there yet

This is an early prototype.

- **Nothing saves by itself.** Use the floppy disk before you close or reload the page.
- No board has been made from the exported files yet. Check the manufacturer's preview carefully before you order.
- There are no copper pours or ground planes.
- No project box has been printed from the exported files yet. Print one and test the fit before you rely on it.
- Connector sizes come from KiCad's footprints and the makers' drawings. Plug sizes are typical ones, and your cable may be bigger.
- Manufacturer limits were copied by hand from their websites and can go out of date. Check them before you order.
- The buck converter uses the component values from the TPS563201 datasheet, but this layout has not been built, simulated or measured.

## Run it yourself

Everything is in `index.html`. Serve the folder with any web server, for example:

```
npx serve
```

It uses [Three.js](https://threejs.org), and [Manifold](https://github.com/elalish/manifold) to cut the holes. Both are loaded from a CDN, so you need an internet connection.

## License

[MIT](LICENSE)
