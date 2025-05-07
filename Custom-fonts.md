## Basic fonts
* Basic fonts contain printable **ASCII** characters **from 32** (SPACE) **to 127** (DELETE), 96 chars total ([CHAR TABLE](https://docs.google.com/spreadsheets/d/1ST6m7UxpTHY_zakYTzh5r-eCZ0AlFbp3a5J34Vjf__0/edit?usp=sharing)).
* Basic fonts support only **English** alphabet (A-Za-z), digits and special chars.
* Basic fonts are PSP projects with 96 frames, 1 layer in each frame named as corresponding symbols.

How to create a **basic font**:
1. Create a new project with **Basic font** template, specify the size from 4x4 to 64x64.
2. Draw all 96 symbols (each layer in each frame) with black color, use **layer name** indicating what symbol to draw (leave SPACE and DELETE symbols empty). Starting from the version 4.11, you can use any color you want.
3. Save the project as PSP, name it as **Font_Name [Author_Name]**.
4. Open **Text Tool** and import your font!

## Localized fonts
You can create custom fonts with any symbols (hieroglyphs, for example).
1. Create a new project with **Default font** template.
2. Create frames for each symbol (1 symbols = 1 frame).
3. Draw symbols (each frame should contain the only layer with a symbol).
4. Name layers as corresponding symbols (use Layer/Rename).
5. Save the project as PSP, name it as **Font_Name [Author_Name]**.
6. Open **Text Tool** and import your font!

For example, refer to [rus7x7](https://raw.githubusercontent.com/hippogamesunity/PixelStudioHub/refs/heads/master/Fonts/rus7x7.psp) font.

## Special symbols
Pixel Studio supports **UTF-16** symbols starting from 3.50 version. If a required symbol is not supported/displayed by the input field, you can use HEX values to name layers that correspond to the symbol. For example, you can enter ߷ ('NKO SYMBOL GBAKURUNEN') with 3 supported  ways: **0x07F7**, **U+07F7** or **\u07F7**.

I'm planning to add [Surrogate Pairs](https://docs.microsoft.com/en-us/globalization/encoding/surrogate-pairs) (**UTF-32**) support in the future.