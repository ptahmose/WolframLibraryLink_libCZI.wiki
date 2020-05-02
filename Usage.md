## OpenCZI[filename]

Opens the specified file. The returned object is a [ManagedLibraryExpression](https://reference.wolfram.com/language/ref/CreateManagedLibraryExpression.html) - which means that the associated object is destroyed if it is not referenced any more. However, the object may be explicitly destroyed with the function `ReleaseCZI`. 

## ReleaseCZI[fileobj]

Closes the specified CZI-document and releases the associated resources.

## CZIGetInfo

Retrieve information about the CZI-document - how many subblocks, the extent in pixels, the number of dimensions (Z, T, C, ...). The return value is a JSON-formatted string.

![CZIGetInfo sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIGetInfo_1.PNG)

## CZIGetSubBlock[fileobj, index]

Gets the bitmap of the subblock with the specified index. The return value is an Image-object.

![CZIGetSubBlock sample](https://github.com/ptahmose/WolframLibraryLink_libCZI/blob/master/doc/content/CZIGetSubBlock_1.PNG)