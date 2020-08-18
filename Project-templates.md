### Layers in frame
**"Layers in frame"** is a generic template with a natural structure: a **Project** is a set of **Animation Clips**, each **Animation Clip** is a set of **Frames**, each **Frame** contains independent set of **Layers**.

_Applicability: use this template in most cases._

### Frames in layer
**"Frames in layer"** is a layer-driven template: a **Project** is a set of **Layers**, each **Layer** is a set of **Animation Clips**, each **Animation Clip** is a set of **Frames**. Thus, when you add, delete, rename or merge layers, this affects all **Frames** of all **Animation Clips**. This template is less flexible than **"Layers in frame"**, but more consistent. By the way, Aseprite has the same project structure.

_Applicability: use this template if you're focused on animations with constant number of layers._

### Basic font
**"Basic font"** template contains 96 frames for creating [basic fonts](https://github.com/hippogamesunity/PixelStudioHub/wiki/Custom-fonts), each layer is named as the symbols it corresponds. After drawing all symbols and saving the project as PSP you'll be able to import it from **Fonts** window.

_Applicability: use this template when making **Fonts**._