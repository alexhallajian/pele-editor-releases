# Pele Editor

Style, customize, animate, and export Mermaid diagrams rendered by [Pele](https://pele.run/) in Obsidian. Right-click a diagram element to change its color, apply a gradient across related elements, pick a saved color preset, or export an image for a social post or presentation. Pele Editor writes styling back to the Mermaid block in your note.

![Diagram styled with Pele Editor|284](images/venn-diagram.png)![Diagram styled with Pele Editor|376](images/scene-analysis-timeline.png)

## New in 1.8.0: Easier Use Case editing

Arrange actors, use cases, and connections with up/down arrows in clearly labeled sidebar sections. Edit a connection’s **From** and **To** fields, or choose **Reverse connection** to swap its ends without recreating the connected items. Dropdowns show current names, including items you just renamed.

Choose **Ellipse** or **Rectangle** for each use case under **Appearance → Use case shape**. Shape choices carry into image and animation exports.

New items and Add forms now scroll into view and briefly highlight orange, with the entry field ready to type. This works across diagram types, helping you keep your place in a long sidebar.

## New in 1.7.0: Find components and order Sankey diagrams

![Findcomponents|376](images/scroll-and-highlight-side-panel.png)

Click a node, label, connection, or plotted value to find its controls in the Pele Editor sidebar. The panel scrolls to the matching field group, then its border fades to bright orange and back. It works across all 32 chart types, including nested items and repeated labels. Click again to locate it again; reduced motion uses a direct jump and a brief static highlight.

Sankey diagrams now have up/down arrows for nodes within each column and for connections sharing a source. Choose **Largest first** to sort node totals within each column, then adjust the order with the arrows. **Use automatic order** restores Pele’s native layout.

Your chosen Sankey order is saved with the diagram and carries into image and animation exports. Values, connections, and colors stay attached to their elements.

## New in 1.6.0: Build in sequence

Turn a diagram into an animation that follows its data and connections. Right-click the diagram, choose **Animate…**, then select **Build in sequence**.

- **Radar:** values grow outward one point at a time, curve by curve, with each fill fading in after its values finish.
- **XY:** bars grow from the axis baseline; lines draw from point to point as their markers appear.
- **Pie:** slices sweep into place one after another.
- **Sankey:** follow each source downstream as its connections grow toward their destinations. Gradients retain the correct color at the advancing edge, and shared downstream routes receive a brief growing highlight.
- **Mindmap and node diagrams:** the first node appears, its connection draws, then the next node appears. Continue through branches and complex networks.
- **Gantt:** task bars grow into place while retaining their scheduled positions.

Legends fade in after the chart finishes. Choose 6 seconds for a simple chart, or 8, 12, or 20 seconds to give a detailed diagram more time to unfold. Export MP4 for a video post or presentation; choose animated PNG or SVG for transparency.

Animation is created locally in Obsidian. Existing entrance presets remain available.

## New in 1.5.0: Edit diagrams in the sidebar

![[images/side-panel.png]]

Click a diagram in Live Preview or Reading view to open **Pele Editor** in Obsidian's right sidebar. Change the title, apply a Color Series, and add or edit the diagram's components in grouped cards. Text and values update the diagram as you type.

- Build visually across all 32 chart types, with Add/Remove controls and arrows for supported ordering.
- Open a component's **Appearance** group for applicable shapes, icons, opacity, outlines, and label styling. Changes are saved with the note and included in exports.
- Write longer Timeline period and event names in wrapping, resizable multiline fields.
- Edit Gantt times, durations, dependencies, and vertical markers. Reorder sections and task rows while retaining schedules; task IDs are shown in cards and on hover.
- Use separate Axes/Curves panels in Radar and Nodes/Connections panels in Sankey. Customize Venn sets and overlaps individually; reordering sets changes circle placement and drawing order.

The existing right-click menus, image export, and animation tools remain available. Use **Pele Editor: Open diagram editor** in the command palette, or the Pele Editor ribbon icon, to open the panel at any time.

## Quick start

1. Open a rendered Mermaid diagram in Obsidian's Reading view or Live Preview.
2. Right-click a supported element on desktop. On mobile, press and hold it for about half a second, then release. For example, open the menu on a timeline section header and choose **Section color…**.
3. Pick a color or choose one from the **Preset** dropdown, then click **Apply**.

Choose **Reset color** to return the element to its series color or the diagram default.

![Diagram styled with Pele Editor](images/color-menu.png)

## Create diagrams with a right-click

Right-click in the note editor and choose **Insert Pele chart** to start with any of 32 diagram types. Then right-click the rendered diagram to add components, rename labels, change values, and remove items.

Forms guide you through chart-specific details: connect Sankey nodes, add Pie slices, build Mindmap branches, insert Kanban columns and cards, choose Venn overlaps, and edit XY or Radar series. **Choose element…** helps you find a small or overlapping part. Removal confirmations show the affected components, and **Undo last diagram edit** restores a recent builder change.

Your colors and supported Customize settings stay with the diagram. Export the result as an image or animation for a presentation or social post.

## Customize diagrams

Right-click a node or another part of a diagram and choose **Customize**. On mobile, press and hold, release, then tap through the menus. The available choices depend on the diagram and the clicked element.

- **Mindmap:** change the clicked root or node to Default, Rectangle, Rounded rectangle, Circle, Cloud, Bang, or Hexagon. Other nodes keep their shapes.
- **Flowchart and Swimlane:** choose from 53 node shapes, grouped into common shapes, containers, documents, geometry, and symbols. Image/icon nodes retain their specialized rendering.
- **Agentflow:** choose one of its six native shapes: Rounded rectangle (Task), Subroutine (Tool), Parallelogram (Input), Diamond (Decision), Lined document (Reference), or Hexagon (Action).
- **Architecture:** change the clicked service or group icon to Cloud, Database, Disk, Internet, Server, or No icon. Use original icon restores an authored icon, including a custom pack or service text icon.
- **Timeline:** choose left-to-right or top-to-bottom layout under Diagram settings → Layout → Direction.
- **Block:** change an ordinary block to one of 14 shapes while retaining its grid position, span, label, and connections.
- **Venn:** customize the clicked set or overlap with fill opacity, outline width/pattern, and bold/italic labels. An overlap also has a fill-color picker. **Diagram settings → All sets** applies appearance controls to all currently declared circles, replacing that property on any individually customized circles. You can customize a single circle again afterward.
- **Diagram settings:** controls include radar grid shape, legend and scale; pie donut hole and legend position; XY labels and axes; sequence participant and message settings; connector curves, spacing, and other supported options.

![Diagram styled with Pele Editor](images/customize-options.png)

The menu provides 160 diagram settings across 29 types, plus controls for individual nodes, Architecture icons, Venn sets, and overlaps. Event Modeling, Ishikawa, and User Journey retain their color/export/animation menus. [The option reference](docs/CUSTOMIZATION-OPTIONS.md) lists the choices and their native settings for all 32 types.

On desktop, Pele Editor uses the operating system's native menus for its full context-menu tree. This avoids Obsidian's stuck nested DOM submenus and does not change the application's menu preference. Mobile keeps the tap-through menus.

Numeric, color, and text settings open a small dialog. **Use default** removes that setting's saved override. Choice menus show the current selection. **Reset diagram settings** restores the diagram's authored settings without clearing individual element overrides or colors. Venn sets and overlaps have **Reset appearance**. Flowchart, Agentflow, and block shape menus offer **Use original shape**; a mindmap's **Default** uses Pele's native default appearance for that node.

Changes are saved to the selected Mermaid block and work in Reading view and Live Preview. Existing labels, relationships, colors, and other note content are preserved. An edited or stale block is rejected rather than overwritten. Customizations render locally and are included in image and animation exports.

## Export images

Right-click anywhere inside a rendered diagram and choose **Export…**. On mobile, press and hold the diagram, then release. Export requires an active trial or license.

- **PNG** creates an image for Instagram, other social platforms, and slide presentations. Choose 1×, 2×, or 4× resolution. Very large images are reduced to a safe size for your device; the preview shows the output dimensions.
- **SVG** keeps the diagram as a scalable vector image for compatible presentation and design apps.
- Choose **Match Obsidian**, **Transparent**, or a custom **Solid color** background. Both formats support transparency. The preview's checkerboard is not included in the file.

The default file name comes from the diagram title. An untitled mindmap uses its root label; other untitled diagrams use “Diagram.” You can edit the name before saving. The export captures the complete rendered diagram, including colors, gradients, labels, and layout. Panning and zooming do not crop it. On desktop, **Save as…** opens the operating system's save dialog. On Android, **Save to device** writes to **Documents/Pele Editor** and displays the saved path. It uses a unique file name for each export and verifies the saved size. This saves to a fixed public folder; it does not open an Android folder picker. If the installed Obsidian app lacks the native file bridge or storage permission is denied, the error is shown and **Save to vault** remains available.

For Android **Gallery/Photos**, choose **PNG**, save to the device, then use **Files/My Files** to move the image from **Documents/Pele Editor** into **Pictures** (or a folder inside Pictures). The plugin does not directly register images in Android's photo library. Keep SVG for presentation and design apps that accept vector files.

On Android, **Open with…** opens the compatible-app chooser, such as Gallery, Lightroom, or another app that accepts the selected image format. It appears when Obsidian provides the native file opener. **Save to device** and **Save to vault** remain available. To use the full sharing menu, open **Files/My Files → Documents → Pele Editor**, select a saved image, and choose **Share**.

On iOS, **Share…** opens native file sharing when Obsidian and the operating system support it for the selected format. Available destinations depend on the device and installed apps. On either mobile platform, **Save to vault** saves a uniquely named file in **Pele exports** without replacing an existing export.

Check the preview before saving. Custom fonts that cannot be embedded may use a fallback, and receiving apps can differ in their SVG font support. Diagrams that reference external image files must embed those images first. For a social post with predictable background colors, use PNG with a solid background.

![Diagram styled with Pele Editor](images/export-menu.png)

## Animate diagrams

Right-click a rendered diagram and choose **Animate…**. On mobile, press and hold the diagram, then release. Animation uses a separate copy, preserving your note, colors, and layout. It requires an active trial or license.

Choose **Gentle rise**, **Slide in**, **Spring pop**, **Soft fade**, or **Middle out**. Middle out starts at a mindmap’s root and expands toward its outer nodes; other diagrams reveal from the center of their content. Titles and legends do not shift that center. The pieces start hidden and arrive in a staggered sequence, with easing or a damped spring for weight. Choose a 2, 3, 4, or 6 second duration, play once or loop, and a transparent, theme, or solid background. **Replay** restarts the preview. With reduced motion enabled, the preview waits for Replay.

**Match Obsidian** is the default background. **Video** is the first export option and is selected by default when the MP4 encoder is available; otherwise it is disabled and animated SVG is selected. Choose an export format, select **Prepare export**, then save. Desktop **Save as…** opens the system dialog. Android retains **Save to device**, **Open with…**, and **Save to vault**; iOS sharing is shown when supported for the prepared file. Closing the dialog cancels an export in progress.

- **Animated SVG** keeps vector detail and transparency. It uses embedded CSS animation and includes no scripts. Open it in a browser or an app that supports SVG animation.
- **Animated PNG** exports at 30 fps and preserves full transparency. It uses a `.png` extension; apps without animation support show the completed diagram as a still image. Large diagrams are scaled to fit the device. Export takes longer than SVG.
- **MP4 video** is offered when the device provides a compatible encoder. It requires a solid or theme background and exports one entrance; repeat the clip in your editor if needed. Keep Obsidian visible during video export. MP4 is the option for video posts and presentations that accept video. Transparent backgrounds use animated PNG or SVG.

The preview checkerboard is not included in exported files. Animation export runs locally and does not upload your diagram. Playback and accepted file types vary by receiving app.

![Diagram styled with Pele Editor](images/animate-options.png)

## Color series

Choose **Color series…** from the same menu, pick a first and last color, and preview the gradient before applying it. Pele Editor spaces the colors across the elements in that series using OKLCH with the shorter hue path. When you add elements to a diagram, the series adjusts to fit.

Choose **Reverse colors** to swap the first and last colors. Both color controls and the preview swatches update immediately. Choose **Apply** to use the reversed gradient, or **Save as preset** to save it under a new name.

Applying a new series replaces individual color choices in that series. You can customize individual elements afterward.

## Color presets

Use **Save as preset** in the color picker to name a single color or a pair of gradient endpoints. You can also add, edit, and delete presets under **Color presets** in the plugin settings. Presets are available from the **Preset** dropdown when styling other diagrams.

The plugin includes four starter Color Series presets:

| Preset | First color | Last color |
| --- | --- | --- |
| Outrun | `#1d90d7` | `#c421bf` |
| Sunset | `#c21919` | `#c46517` |
| Flame | `#e37316` | `#143bd7` |
| Iceberg | `#8ebbf5` | `#0c32ed` |

Starter presets are added once when you install or upgrade. Existing presets are kept, including any Color Series preset with the same name. You can edit or delete the starter presets; they will not be restored on every restart. Reversing a preset in the picker changes the current gradient without changing the saved preset.

## Supported diagrams

Pele Editor supports the 32 diagram types in the [Pele examples](https://pele.run/examples), including flowcharts, timelines, sequence diagrams, Gantt charts, mindmaps, and architecture diagrams. Available color controls depend on the diagram type and the element you click.

## Trial and pricing

Pele Editor requires Obsidian 1.15.0 or later on desktop or mobile. In **Settings → Pele Editor**, choose **Start trial** to try coloring, diagram customization, and image/animation export free for seven days. After the trial, a one-time purchase of **$5 USD** is required to continue changing diagram colors and appearance, managing presets, and exporting images and animations. Diagrams keep displaying the styles you already saved.

To purchase, choose **Buy for $5** in the plugin settings. Dodo Payments emails your license key after purchase. Paste that key into **License key** and choose **Activate**.

## Privacy and network use

Pele Editor stores the trial start time, presets, and license activation in your vault's plugin settings. Diagram styles are written to your notes and rendered locally. Image export runs locally. It copies the selected diagram without changing your note or uploading it. Fonts available in the app are embedded when possible; export does not download remote fonts. On desktop, the save dialog writes only to the location you choose. On Android, **Save to device** writes a user-requested copy into the public **Documents/Pele Editor** folder through the native file bridge. Older Android versions may request storage permission. **Open with…** writes a copy into the plugin's cache folder inside your vault and asks Android to open it in a compatible app. Copies older than 24 hours are removed when preparing a later export for another app; recent copies remain readable by receiving apps. On iOS, native sharing hands the image to the app you choose; the native bridge may keep a temporary image in the app cache. The explicit **Save to vault** fallback creates an image in **Pele exports**.

Dodo Payments handles checkout and license verification. During activation, the plugin sends your license key and the label “Pele Editor” to Dodo Payments. After activation, it sends the key and activation ID to verify access when the plugin starts and once a day while it stays enabled. A previously verified license keeps editing available if the service is temporarily unreachable. Your notes and diagrams stay in Obsidian during these checks.

## Software license

The original Pele Editor code is proprietary, and the source repository is private. See [LICENSE](LICENSE) for the usage terms and the licenses of the template and bundled components.

## Local development

Use Obsidian Desktop with Pele rendering. If you have access to the source repository, install dependencies and start the development build from that repository:

```sh
npm install
npm run dev
```

For local testing, place the generated `main.js`, `manifest.json`, and `styles.css` together in `.obsidian/plugins/pele-editor/` inside a test vault. The stylesheet displays the Color Series swatch preview. Enable **Pele Editor** under **Settings → Community plugins**. If the plugin is already enabled, reload it after replacing the build.

