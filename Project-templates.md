* **Layers in frame** is a generic template with a natural structure: a **Project** is a set of **Animation Clips**, each **Animation Clip** is a set of **Frames**, each **Frame** contains independent set of **Layers**.

Applicability: Use this template in most cases.

* **Frames in layer** is a layer-driven template: a **Project** is a set of **Layers**, each **Layer** is a set of **Animation Clips**, each **Animation Clip** is a set of **Frames**. Thus, when you rename, merge or delete a layers, this affects all **Frames** of all **Animation Clips**. Use this template if you're focused on animations with constant number of layers. This template is less flexible than **Layers in frame**.

* **Basic font** template contains 96 frames for creating [basic fonts](https://github.com/hippogamesunity/PixelStudioHub/wiki/Custom-fonts), each layer is named as the symbols it corresponds. After drawing all symbols and saving the project as PSP you'll be able to import it from **Fonts** window. Use this template when making **Fonts**.