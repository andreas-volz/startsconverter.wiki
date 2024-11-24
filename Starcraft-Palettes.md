## Abstract
The meaning of this article is to document the basic understanding of what different palette types are existing in Starcraft, what is their difference and for what are they used.

## What is a Palette Image?
A palette image or indexed color image is...

_"a technique to manage digital images' colors in a limited fashion, in order to save computer memory and file storage, while speeding up display refresh and file transfers. It is a form of vector quantization compression"_ **Source:** [Wikipedia](https://en.wikipedia.org/wiki/Indexed_color)

When Starcraft 1 was released in 1998 this argument was really valid and allows great graphical features on a really slow hardware in comparison with today. The limitations of palette images (e.g. no alpha transparency) have been worked around sometimes in a very creative way by Blizzard engineers.

As comparison the [RGBA](https://en.wikipedia.org/wiki/RGBA_color_model) image type allows more flexible features like real alpha blending. So some palette images are converted into RGBA images while the exporting. But this will be explained in details later.

## GRP Files and Palettes
This article doesn't cover any details about GRP files. Only the fact that the GRP file contains the pixel information and reference to a RGB palette but no RGB color information at all. The RGB color information is stored in the different palette types. So different visual effects could be realized with the same pixel information. This was a huge benefit in regards of speed and space in 1998. 

## Different Palette types
There are basically three different palette types in Starcraft which will be explained in more details here and also the startool implementation.
1. PCX Palette
2. PCX2D Palette
3. WPE Palette

### PCX Palette
The game\\tunit.pcx is a good example to explain the PCX Palette. It's just not really used inside of Stargus as player coloring in a Stratagus engine feature. But this is no problem. It is the same concept with each palette.

So here you see how the PCX file looks like in Gimp (left part) with the palette windows (right part) opened:
![tunit_pcx.png](https://github.com/andreas-volz/startsconverter/wiki/images/tunit_pcx.png)

The concept in Starcraft is pretty interesting. All PCX palettes share some areas in the data which always contain the same RGB information. So for those areas it has no difference which palette is used. Other palette indices have a special meaning which is explained later. But in this example about unit coloring the magic indices are from #8 to #15 in the palette. The following picture will show you a Gimp mock-up what happens in the engine (or startool). It basically copies the image position (here the red unit) colors from their respective position into the palette position. To copy which color to which place is somehow very magic and will be documented below as far as known and relevant for stargus.

![tunit_map.png](https://github.com/andreas-volz/startsconverter/wiki/images/tunit_map.png)

In the context of startool classes this is realized by this function call Pcx::mapIndexPalette().

Following image shows how startool could use this mechanism to generate the same Grp with helo of the same PCX palette using the mapIndexPalette() call which unit color is generated. As said before this is a bad example in Stratagus as it's not used in this example, but good to explain the concept.

![marine_mapping.png](https://github.com/andreas-volz/startsconverter/wiki/images/marine_mapping.png)

There are several magic positions in the palette which have a special meaning.

* #0
  * Black color
  * Shared same RGB between all palettes
* #1-#13:
  * Remapping specific colors
  * e.g. Unit coloring or command icon palette in different color schemes
* #14-#199
  * Shared same RGB between all palettes
* #200-#254: 
  * Tileset specific RGB values (Badlands, Installation,...)
  * Used to generate some sort of semi-alpha effect with the used background in the original engine
* #255
  * White color
  * Shared same RGB between all palettes

Transparent pixels are encoded direct in the GRP format itself and not the palette mapping.

The *fram.grp images are colored with palette indexes #192-#193 for the shields outline, #208-#211 for the normal wireframe style (with random coloring), and #216-#219 for the heatmap style (like zerg).

According to the amount of missing health/shields, these pixels are remapped to the following positions in twire.pcx (beginning with full HP from the left):

* #192 (inner shields): 3, 4, 5, 6, 7, 8, 9, 2
* #193 (outer shields): 4, 5, 6, 7, 8, 9, 2, 2
* #208-211 (wireframe sections): 1, 0, 10
* #216 (bright inner heatmap): 0, 1, 1, 19, 19, 14
* #217 (dark inner heatmap): 1, 18, 18, 11, 11, 6
* #218 (bright outer heatmap): 18, 20, 20, 10, 13, 7
* #219 (dark outer heatmap): 10, 12, 16, 16, 6, 8
* Positions #15, #17, and #21-#23 in twire.pcx appear to be unused, at least under normal circumstances.

### PCX2D Palette
The basic concept is similar as with normal PCX palettes. The pixel position in the image data is used to remap the palette and so generate a new palette to export GRP images. The difference here is that a second dimension is used to generate some "blending effect" with the background pixels. This is called "pre-multiplied alpha" effect.

![ofire.png](https://github.com/andreas-volz/startsconverter/wiki/images/ofire.png)

The game basically samples the pixel indices of the terrain/units/images beneath it and cross-references them with those of the GRP image. For example, if one pixel on the GRP image is index 8 in the GRP, and the visible pixel beneath is index 64, the game will use the color found at Row 8 Column 65 in ofire.pcx. The game will reference the palette index of that pixel in ofire.pcx to color the pixel in-game according to the color found at that index number in the tileset palette. For more details about the algorithm please check the source code.

The Stratagus engine doesn't have an implementation to support that feature of palette based alpha blending simulation effect. But it offers a much more flexible feature with RGBA image blending. First see here an example of a generated alpha transparent explosion.

![explosion_alpha.png](https://github.com/andreas-volz/startsconverter/wiki/images/explosion_alpha.png)

As there is not a 100% correct formula to do a "un-pre-multiply" calculation a pretty good algorithm is implemented in startool to calculate a alpha effect by first applying a maximum brightness and then blending against a reference color (here: black). Afterwards the image is saved as real RGBA data image. The advantage is that this image could be blend over each background and not limited to the pre-multiplied pixel of the PCX2D palette.

### WPE Palette
A WPE palette is used in the tileset specific palettes. On file level this is a RGBx format where the fourth component is unused and thrown away while processing. The Contructor of class Palette is able to hide this and in further refering a WPE palette could be seen as normal PCX palette.
All the GRPs in thingy\tileset\ashworld\* (or any other tileset) needs to be converted by the usage of the correct WPE palette. _(Please note that a few specific GRPs need also to be converted with WPE palettes instead of tunit palette. The reason is currently unknown. Please check the code for latest information.)_

## Link to images.dat
The images.dat Kaitai parser offers the functions `draw_function()` and `remapping()` to find out which palette is used to generate an image from a GRP file. Please check the Kaitai API docs.