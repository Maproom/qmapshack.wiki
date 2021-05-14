[Prev](PaletteTool) (Color palette tool) | [Home](QMTHome) | [Manual](QMTDocMain) | [Index](QMTAxAdvIndex) | (Properties of some commonly used coordinate systems) [Next](EpsgOverview)
- - -

***Table of contents***

* [Optional GDAL settings](#user-content-optional-gdal-settings)


* * * * * * * * * *



# Optional GDAL settings

___Feature available starting with QMS/QMT dev version commit 80d4164 (May 13 12:53:35 2021 +0200)!___


QMapTool uses some GDAL tools ([`gdalwarp, gdaladdo, gdal_translate, gdalbuildvrt`][GDALTools]) for the manipulation of map images together with some default parameters that proofed to work with most installations. Experienced users may change these default parameters to equilibrate performance, image file size, and image accuracy. For this purpose, the [cut][CutTool], the [reference][ReferenceTool], and the [color palette tool][PaletteTool] provide a group box where some GDAL parameters can be set by the user. 

![GDAL settings][GDALSet]


The setting of user-defined GDAL parameters should be enabled with a click on the `GDAL parameter` checkbox (in the palette tool the `Combined file` radio button must be selected first!). After that the following parameters can be set:

* The [**resampling method**][GDALResample] (not possible for the palette tool!): select the checkbox and choose one of the [methods][Resampling] offered in the combobox. [Resampling][Wikipedia] is the process of changing the physical number of pixels in an image. It is applied while resizing or rotating an image. This method defines the throwing away of pixels when resampling the image to a smaller size, and the adding of pixels when resampling the image to a larger size
* The [**compression method**][GDALCompress] for the GeoTIFF output: select the checkbox and choose one of the [methods][GDALCompress1] offered in the combobox. Using compression decreases the amount of space you need for your data but it will also increase the amount of time to read and write data. The output file size and the image quality depend on the compression method.
* The [**tile structure**][GDALTiles] of the image: select the checkbox and choose a pixel size for the tiles. When this option is enabled, data is stored and compressed in blocks (tiles) rather than line by line. This may result in faster loading of the image file.
* Other [**GDAL parameters**][GDALCommon] (not possible for the palette tool!): Use the line edit field to insert the wanted parameters in the form `-parameter value` where parameter should be taken from the [synopsis of the GDAL tool][GDALTools] and where `value` can be empty.


[GDALSet]:       QMapTool/images/GDALSettings.png "Gdal user settings"

[CutTool]:       CutTool                          "Cut tool"
[ReferenceTool]: ReferenceTool                    "Reference tool"
[PaletteTool]:   PaletteTool                      "Palette tool"

[GDALTools]:     https://gdal.org/programs/ "GDAL tools"

[Resampling]:    https://guideencodemoe-mkdocs.readthedocs.io/encoding/resampling/ "Resampling methods"
[Wikipedia]:     https://en.wikipedia.org/wiki/Image_scaling                       "Image scaling"
[GDALResample]:  https://gdal.org/programs/gdalwarp.html#cmdoption-gdalwarp-r      "Resampling methods"

[GDALCommon]:    https://gdal.org/programs/raster_common_options.html              "GDAL common options"
[GDALCompress]:  https://gdal.org/programs/raster_common_options.html?highlight=compression#cmdoption-co "Compression"
[GDALCompress1]: https://gdal.org/drivers/raster/gtiff.html#creation-options                             "Compression methods"
[GDALTiles]:     https://gdal.org/tutorials/warp_tut.html?highlight=tiles#performance-optimization       "GDAL tiles"

- - -
[Prev](PaletteTool) (Color palette tool) | [Home](QMTHome) | [Manual](QMTDocMain) | [Index](QMTAxAdvIndex) | [Top](#) | (Properties of some commonly used coordinate systems) [Next](EpsgOverview)
