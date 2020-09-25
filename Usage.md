## OpenCZI[filename]

Opens the specified file. The returned object is a [ManagedLibraryExpression](https://reference.wolfram.com/language/ref/CreateManagedLibraryExpression.html) - which means that the associated object is destroyed if it is not referenced any more. However, the object may be explicitly destroyed with the function `ReleaseCZI`. 

## ReleaseCZI[fileobj]

Closes the specified CZI-document and releases the associated resources.

## CZIGetInfo[fileobj]

Retrieve information about the CZI-document - how many subblocks, the extent in pixels, the number of dimensions (Z, T, C, ...). The return value is a JSON-formatted string.

![CZIGetInfo sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIGetInfo_1.PNG)

## CZIGetSubBlock[fileobj, index]

Gets the bitmap of the subblock with the specified index. The return value is an Image-object.

![CZIGetSubBlock sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIGetSubBlock_1.PNG)

## CZIGetSubBlockData[fileobj, index, options]

This method allows to read the various parts of a subblock - the bitmap, its coordinate and associated XML-information. The optional `options` argument allows to choose which information to retrieve; if `options` is not given, then all information is retrieved.

![CZIGetSubBlockData sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIGetSubBlockData_1.PNG)

## CZIGetScaling[fileObj]

Retrieve the scaling - this gives the size of a pixel in X-, Y- and Z-direction in units of meters.

![CZIGetScaling sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIGetScaling_1.PNG)

## CZISingleChannelScaledComposite[fileobj,x,y,w,h,zoom,coord,backgroundColor]

Get a tile-composite for the specified region-of-interest (given by `x`,`y`,`w`,`h`) for the specified plane (given by `coord`) with the specified zoom-factor (given by `zoom`).
`zoom` is a number between 1 and 0, and the pixel-size of the resulting image will be `zoom` * `w` and `zoom` * `h`.
Parts of the image not covered by a tile will have the color indicated by `backgroundColor`, which is given as a normalized RGB-value.

![CZISingleChannelScaledCompositesample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZISingleChannelScaledComposite_1.PNG)


## CZIMultiChannelScaledComposite[fileobj,x,y,w,h,zoom,coord,displaySettings]

![CZIMultiChannelScaledComposite1 sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIMultiChannelScaledComposite_1_1.PNG)

![CZIMultiChannelScaledComposite2 sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIMultiChannelScaledComposite_1_2.PNG)

![CZIMultiChannelScaledComposite3 sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIMultiChannelScaledComposite_1_3.PNG)

![CZIMultiChannelScaledComposite4 sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIMultiChannelScaledComposite_1_4.PNG)

![CZIMultiChannelScaledComposite5 sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIMultiChannelScaledComposite_1_5.PNG)

## CZIQuerySubblocks[fileobj,querystring,maxnoofids]

This function gives a list (of subblocks-ids) of all subblocks matching the condition specified by 'querystring'. The optional argument maxnoofids allows to limit the number of ids that are being returned at max.