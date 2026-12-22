Two ways to draw out what you're learning or planning, new in 1.16. Both are on the **Draw** card of the panel's Notes tab, and everything you make is saved as a plain Markdown note in your [notes](Notes-and-Sticky-Notes), so it's searchable, linkable and opens in Obsidian too.

## Mermaid diagrams

Type [Mermaid](https://mermaid.js.org) code on the left and the diagram draws itself on the right as you type, in your theme's colors. It works offline: Pomo draws it all itself, with no browser and nothing sent anywhere.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/diagrams.png" alt="The diagram builder: Mermaid code for a morning routine flowchart on the left, and the flowchart drawn on the right, from Wake up through Coffee or tea to Focus" width="100%"></p>

- **Flowcharts, sequence diagrams, state diagrams, pie charts and mind maps.** Start from one of the *Templates*, or paste in code from anywhere. Flowcharts get every node shape, arrow and subgraph, sequence diagrams their loops, notes and activations, and state diagrams their choices, forks and joins. The code side has line numbers and colors, and Tab indents.
- **Not drawn (yet):** class diagrams, Gantt charts and the newer `A@{ shape: ... }` syntax. Pomo tells you when it sees one.
- **Mistakes are pointed out kindly.** If a line doesn't make sense, the diagram keeps its last good drawing and tells you which line to look at.
- **Kept as a note.** Save (Ctrl+S) puts it in the *Diagrams* folder of your notes as a Mermaid block, which GitHub, Obsidian and Notion draw too. *Open* brings any of them back, and a diagram in your recent notes on the Notes tab opens straight in the builder.
- **Take it anywhere.** *Export PNG* or *Export SVG* saves a picture, and *Copy image* puts one on the clipboard to paste into a chat or a doc. Ctrl+wheel zooms, dragging moves the diagram around, and Ctrl+0 fits it.
- **A draft that waits.** What you're typing is kept until you save, even if Pomo closes.

## Mind maps

Your main idea sits in the middle, and its branches spread out to the left and right, each in its own pastel color.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/mind_map.png" alt="A mind map of SQL: the main idea in the middle, with Basics, Joins, Indexes and Practice branching out in pink, blue, yellow and green, and the ideas under each" width="100%"></p>

### With the keyboard

| Key | What it does |
|---|---|
| Tab | Adds an idea under the one you picked, ready to type |
| Enter | Adds an idea beside it (on the main idea, a new branch) |
| Just type, F2 or double-click | Renames it in place; Enter keeps it, Esc puts the old name back |
| Delete or Backspace | Removes the idea and everything under it |
| Space | Folds a branch away, or opens it again |
| Arrow keys | Move between ideas; Alt+Up and Alt+Down reorder them |
| Ctrl+Z, Ctrl+Y | Undo and redo anything, even New and Open |
| Ctrl+0, Ctrl+= and Ctrl+- | Fit the whole map, zoom in and out |
| Ctrl+S | Save |

### With the mouse

- Click an idea to pick it. Drag it onto another to move it there, with everything under it.
- Drag the empty space to look around; the wheel scrolls and Ctrl+wheel zooms.
- A folded idea shows how many ideas it hides: click the count to open it.

### Saving and sharing

- **Save** puts the map in the *Mind maps* folder of your notes as a bulleted outline, named after the main idea. Saving again writes over the same note, and renaming the main idea renames the note (with links to it fixed).
- **Open** turns any note with a bulleted outline, or a Mermaid mindmap, into a map. A note from elsewhere is never written over: saving puts the map in *Mind maps*.
- **Export PNG** saves a picture of the map, and **Copy as Mermaid** copies it as a Mermaid mindmap for GitHub, Notion or Obsidian.
- What you're working on is kept as a draft until you save, even if Pomo closes.
