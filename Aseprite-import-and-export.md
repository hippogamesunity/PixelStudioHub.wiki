# Aseprite import and export

Pixel Studio can open Aseprite files (`.ase` and `.aseprite`) and export projects as `.aseprite` files. This lets you move artwork and animations between Pixel Studio and Aseprite while keeping supported layers, frames, linked cels, and animation tags.

Keep a **PSP** or **PSX** copy as your Pixel Studio working project. Aseprite export contains the active clip and does not include Pixel Studio's editing history, audio, or all project settings.

## Importing from Aseprite

1. Open the main menu and choose **Open**, or use **Open from Files** in the open options.
2. Select a `.ase` or `.aseprite` file. You can also open a file through **Storage**.
3. Edit the imported project in Pixel Studio.

The file opens as an **Advanced Template** project with one clip. Aseprite tags become **frame groups** within that clip; they do not become separate clips.

Import supports RGB/RGBA (32-bit), grayscale with alpha (16-bit), and indexed-color (8-bit) files. Indexed and grayscale images are converted to RGBA pixels for editing.

## Exporting to Aseprite

1. Select the clip you want to export.
2. Open the main menu and choose **Save**. Use the save options if you want to choose **Save to Files** or **Save to Storage**.
3. In the **Image format** controls, open the additional formats and choose **Aseprite**.
4. Enter a file name and save the `.aseprite` file.
5. Open the exported file in Aseprite.

After importing an Aseprite file, an **ASEPRITE** shortcut also appears among the main format buttons in the save dialog. Other projects can use the additional formats list. Aseprite export is available when saving to files or Storage; it is not available through **Save to Photos**.

The export includes **all frames of the active clip**, together with its frame groups as Aseprite tags. It does not combine multiple clips or export only the selected frame group.

Export uses the original project canvas size. The image scale setting in the save dialog does not resize an Aseprite export; resize the project itself if you need different dimensions.

## Supported data

| Data | Support |
| --- | --- |
| Canvas and pixels | Canvas dimensions, pixel colors, and alpha transparency. Export always uses 32-bit RGBA. |
| Animation | Frame order and individual frame durations. Export rounds durations to whole milliseconds. |
| Layers | Layer names, order, visibility, basic lock state, and opacity, subject to the constraints below. |
| Layer groups | One level of groups, including names, membership, order, visibility, and collapsed state. |
| Linked cels | Links to artwork in another frame of the same layer. Individual offsets on linked cels are not preserved. |
| Empty cels | Missing cels are retained as empty timeline cells unless artwork is added to them. |
| Animation tags | Names, frame ranges, Forward, Reverse, Ping-pong, and Ping-pong Reverse playback, repeat counts, colors, and text user data. |
| Palette | Palette colors are imported when present. Export writes the palette stored in the project, if available. |

## Compatibility and limitations

### Files that cannot be imported

Import stops with an error if the file contains any of the following:

- **Tilemap layers**.
- **Nested layer groups**: a group inside another group.
- A layer or group blend mode other than **Normal**.
- Layer group opacity below **100%**.

Prepare a compatible copy in Aseprite before importing. Rasterize tilemap layers and simplify unsupported groups or blending while preserving the appearance you need.

### Data that is converted or omitted

- **Indexed and grayscale modes:** the exported file is RGBA, even if the source used another color mode. Palette changes between frames are reflected in imported pixels, but export writes one project palette. Palette entry names are not retained.
- **Cel position and bounds:** ordinary cels are expanded to the canvas size. Their original bounding boxes and offsets are not retained as separate metadata, and pixels outside the canvas are discarded. Linked cels reuse the source artwork without applying their own position offsets.
- **Cel opacity:** layer opacity and cel opacity are combined on import. Their separate values are not retained. If this produces different opacity values for the same layer across frames, Aseprite export is rejected; see the layer constraints below.
- **Per-cel Z-order:** changes to the stacking order of individual cels are not imported or exported.
- **Additional metadata:** slices, color profiles, pixel aspect ratio, grid settings, and custom properties are not preserved. Text and color user data are supported for animation tags; user data attached to other objects is omitted.
- **Background:** an Aseprite background layer is imported as an ordinary image layer. When Pixel Studio's project background is enabled, export adds a separate **Background** layer containing its color.

### Project and layer constraints for export

**Advanced Template** provides the closest match to Aseprite's timeline. Compatible **Simple Template** projects are converted automatically in a copy for export. Layers are matched by name, and missing layers in individual frames become empty cels. This conversion rebuilds the layer layout and clears the Simple project's layer groups in the exported copy. Font-template projects cannot use this conversion.

Within the exported clip, every frame must have the same layer layout. Each layer must keep the same name, opacity, visibility, and lock state across frames. Layer groups must also keep the same names, positions, membership, visibility, and collapsed state. Pixel contents can change between frames, and linked cels are supported.

If export reports that a layer's properties cannot be represented, make those properties consistent across frames. For Simple projects, also check that layers intended to match have consistent names and ordering.

An exported frame cannot last longer than **65.535 seconds**.

See also: [Project templates](https://github.com/hippogamesunity/PixelStudioHub/wiki/Project-templates) and [Image formats](https://github.com/hippogamesunity/PixelStudioHub/wiki/Image-formats).