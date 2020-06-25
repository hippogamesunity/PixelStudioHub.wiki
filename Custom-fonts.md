## Basic fonts
* Basic fonts contain printable **ASCII** characters **from 32** (Space) **to 127** (~) and 128 (DEL), 96 chars total.
* Basic fonts support only **English** alphabet (A-Za-z), digits and special chars.
* Basic font's texture is a **16x6** char table, this means there are 6 lines with 16 chars each.
* Each char's size is arbitrary. If we choose the size for each char as 8x8 px, thus the font texture will be 128x48 px (16x6 * 8x8).

![Screenshot](https://github.com/hippogamesunity/PixelStudioHub/blob/master/Images/Screenshot.png)

Here is a basic font example texture (you can save and use is as a reference):

![Example](https://github.com/hippogamesunity/PixelStudioHub/blob/master/Images/Example%20Font%20%5BPixel%20Studio%5D.png)

Refer to ASCII table:
![ASCII Table](https://github.com/hippogamesunity/PixelStudioHub/blob/master/Images/ASCII.png)

So here are the steps to create you first font:
1. Create a 128x48 px texture (if we assume that each cell will be 8x8)
2. Enable grid and choose the size 8x8 px (alternatively you can use a chess white/gray pattern)
3. Draw a symbol in each cell (use ASCII) with a **black color** (you can fill a background with any colors, except black)
4. Save your texture as "**Font_Name [Font_Author].png**"
5. Open **Text Tool** and import your font!

## Advanced fonts
You can create advanced fonts with any characters (hieroglyphs, for example).
1. Create a text meta-file "**Font_Name [Font_Author].meta**" with the chars you need. Here is the [example](https://github.com/hippogamesunity/PixelStudioHub/blob/master/Images/Example%20Font%20%5BPixel%20Studio%5D.meta). You can use any row length (not only 16 as in basic fonts), but make sure that all lines have the same length (except the last one).
2. Create a font texture "**Font_Name [Font_Author].png**" that will be mapped to your meta file. PNG and META files should have the same name and the same location.
3. Open **Text Tool** and import your font, the meta-file will be included automatically (if exists).