# Pele Editor 1.6.0 — Build in sequence

New **Animate → Entrance → Build in sequence** preset:

- Radar values grow outward one vertex at a time, curve by curve. Each curve’s fill fades in after its values finish.
- XY bars grow from the axis baseline. Line plots draw from point to point, revealing markers on arrival. Vertical/horizontal axes and negative values are supported.
- Pie wedges sweep into place one slice at a time.
- Sankey follows each source downstream. Ribbons reveal fixed OKLCH shorter-hue gradients, including the correct intermediate color at the advancing tip. Shared downstream paths receive a brief growing highlight for the next source.
- Mindmap, Flowchart, C4, Class, ER, State, and other supported node diagrams draw connections before revealing receiving nodes. Cycles, merges, and disconnected components complete without repeating nodes.
- Gantt task bars grow from their scheduled starts, followed by their labels. Milestones appear in sequence.
- Legends fade in once the data build finishes.

The same sequence drives preview, MP4, animated PNG, and script-free animated SVG. Transparent backgrounds remain available for SVG and PNG. Selecting this preset starts at six seconds; 8, 12, and 20 second durations are available for complex diagrams. Existing entrances remain available.

Requires Obsidian 1.15.0 or later. Existing trial, licenses, presets, notes, and saving options continue to apply.
