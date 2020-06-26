## Basic fonts
* Basic fonts contain printable **ASCII** characters **from 32** (Space) **to 127** (DEL), 96 chars total ([CHAR TABLE](https://docs.google.com/spreadsheets/d/1ST6m7UxpTHY_zakYTzh5r-eCZ0AlFbp3a5J34Vjf__0/edit?usp=sharing)).
* Basic fonts support only **English** alphabet (A-Za-z), digits and special chars.
* Basic font's texture is a **16x6** char table, this means there are 6 lines with 16 chars each.
* Each char's size is arbitrary. If we choose the size for each char as 8x8 px, thus the font texture will be 128x48 px (16x6 * 8x8).
* Alternatively, a basic font can be a project with 96 frames, 1 layer in each frame named as corresponding symbols.

So here are the steps to create a **basic font**:
1. Create a new project with **Basic font** template, specify the size from 4x4 to 64x64.
2. Draw all 96 symbols (each layer in each frame), use layer name indicating what symbol to draw (leave SPACE and DELETE symbols empty)
3. Save the project as PSP, name it as **Font_Name [Font_Author]**
4. Open **Text Tool** and import your font!

## Custom fonts
You can create custom fonts with any symbols (hieroglyphs, for example).
1. Create a new project with Default template
2. Create frames for each symbol (1 symbols = 1 frame)
3. Draw symbols (each frame should contain the only layer with a symbol)
4. Name layers as corresponding symbols (use Layer/Rename)
5. Save the project as PSP, name it as **Font_Name [Font_Author]**
6. Open **Text Tool** and import your font!