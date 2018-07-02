<a name="daikon"></a>

## daikon : <code>\*</code> \| <code>Object</code>
daikon

**Kind**: global variable  

* [daikon](#daikon) : <code>\*</code> \| <code>Object</code>
    * [.Dictionary](#daikon.Dictionary) : <code>Object</code> \| <code>\*</code>
        * [.getVR(group, element)](#daikon.Dictionary.getVR) ⇒ <code>string</code>
        * [.getDescription(group, element)](#daikon.Dictionary.getDescription) ⇒ <code>string</code>
    * [.Image](#daikon.Image) : <code>function</code>
        * [.getCols()](#daikon.Image+getCols) ⇒ <code>number</code>
        * [.getRows()](#daikon.Image+getRows) ⇒ <code>number</code>
        * [.getSeriesDescription()](#daikon.Image+getSeriesDescription) ⇒ <code>string</code>
        * [.getSeriesInstanceUID()](#daikon.Image+getSeriesInstanceUID) ⇒ <code>string</code>
        * [.getSeriesNumber()](#daikon.Image+getSeriesNumber) ⇒ <code>number</code>
        * [.getEchoNumber()](#daikon.Image+getEchoNumber) ⇒ <code>number</code>
        * [.getImagePosition()](#daikon.Image+getImagePosition) ⇒ <code>Array.&lt;number&gt;</code>
        * [.getImageDirections()](#daikon.Image+getImageDirections) ⇒ <code>Array.&lt;number&gt;</code>
        * [.getImagePositionSliceDir(sliceDir)](#daikon.Image+getImagePositionSliceDir) ⇒ <code>number</code>
        * [.getModality()](#daikon.Image+getModality) ⇒ <code>string</code>
        * [.getSliceLocation()](#daikon.Image+getSliceLocation) ⇒ <code>number</code>
        * [.getSliceLocationVector()](#daikon.Image+getSliceLocationVector) ⇒ <code>Array.&lt;number&gt;</code>
        * [.getImageNumber()](#daikon.Image+getImageNumber) ⇒ <code>number</code>
        * [.getTemporalPosition()](#daikon.Image+getTemporalPosition) ⇒ <code>number</code>
        * [.getTemporalNumber()](#daikon.Image+getTemporalNumber) ⇒ <code>number</code>
        * [.getSliceGap()](#daikon.Image+getSliceGap) ⇒ <code>number</code>
        * [.getSliceThickness()](#daikon.Image+getSliceThickness) ⇒ <code>number</code>
        * [.getImageMax()](#daikon.Image+getImageMax) ⇒ <code>number</code>
        * [.getImageMin()](#daikon.Image+getImageMin) ⇒ <code>number</code>
        * [.getDataScaleSlope()](#daikon.Image+getDataScaleSlope) ⇒ <code>number</code>
        * [.getDataScaleIntercept()](#daikon.Image+getDataScaleIntercept) ⇒ <code>number</code>
        * [.getWindowWidth()](#daikon.Image+getWindowWidth) ⇒ <code>number</code>
        * [.getWindowCenter()](#daikon.Image+getWindowCenter) ⇒ <code>number</code>
        * [.getPixelSpacing()](#daikon.Image+getPixelSpacing) ⇒ <code>Array.&lt;number&gt;</code>
        * [.getImageType()](#daikon.Image+getImageType) ⇒ <code>Array.&lt;string&gt;</code>
        * [.getBitsStored()](#daikon.Image+getBitsStored) ⇒ <code>number</code>
        * [.getBitsAllocated()](#daikon.Image+getBitsAllocated) ⇒ <code>number</code>
        * [.getFrameTime()](#daikon.Image+getFrameTime) ⇒ <code>number</code>
        * [.getAcquisitionMatrix()](#daikon.Image+getAcquisitionMatrix) ⇒ <code>Array.&lt;number&gt;</code>
        * [.getTR()](#daikon.Image+getTR) ⇒ <code>number</code>
        * [.getTag(group, element)](#daikon.Image+getTag) ⇒ [<code>Tag</code>](#daikon.Tag)
        * [.getPixelData()](#daikon.Image+getPixelData) ⇒ [<code>Tag</code>](#daikon.Tag)
        * [.getRawData()](#daikon.Image+getRawData) ⇒ <code>ArrayBuffer</code>
        * [.getInterpretedData(asArray, asObject, frameIndex)](#daikon.Image+getInterpretedData) ⇒ <code>Float32Array</code> \| <code>Array</code> \| <code>object</code>
        * [.hasPixelData()](#daikon.Image+hasPixelData) ⇒ <code>boolean</code>
        * [.getOrientation()](#daikon.Image+getOrientation) ⇒ <code>string</code>
        * [.isMosaic()](#daikon.Image+isMosaic) ⇒ <code>boolean</code>
        * [.isPalette()](#daikon.Image+isPalette) ⇒ <code>boolean</code>
        * [.isCompressed()](#daikon.Image+isCompressed) ⇒ <code>boolean</code>
        * [.isCompressedJPEG()](#daikon.Image+isCompressedJPEG) ⇒ <code>boolean</code>
        * [.isCompressedJPEGLossless()](#daikon.Image+isCompressedJPEGLossless) ⇒ <code>boolean</code>
        * [.isCompressedJPEGBaseline()](#daikon.Image+isCompressedJPEGBaseline) ⇒ <code>boolean</code>
        * [.isCompressedJPEG2000()](#daikon.Image+isCompressedJPEG2000) ⇒ <code>boolean</code>
        * [.isCompressedJPEGLS()](#daikon.Image+isCompressedJPEGLS) ⇒ <code>boolean</code>
        * [.isCompressedRLE()](#daikon.Image+isCompressedRLE) ⇒ <code>boolean</code>
        * [.getNumberOfFrames()](#daikon.Image+getNumberOfFrames) ⇒ <code>number</code>
        * [.getNumberOfSamplesPerPixel()](#daikon.Image+getNumberOfSamplesPerPixel) ⇒ <code>number</code>
        * [.getPixelRepresentation()](#daikon.Image+getPixelRepresentation) ⇒ <code>number</code>
        * [.getPhotometricInterpretation()](#daikon.Image+getPhotometricInterpretation) ⇒ <code>string</code>
        * [.getPatientName()](#daikon.Image+getPatientName) ⇒ <code>string</code>
        * [.getPatientID()](#daikon.Image+getPatientID) ⇒ <code>string</code>
        * [.getStudyTime()](#daikon.Image+getStudyTime) ⇒ <code>string</code>
        * [.getTransferSyntax()](#daikon.Image+getTransferSyntax) ⇒ <code>string</code>
        * [.getStudyDate()](#daikon.Image+getStudyDate) ⇒ <code>string</code>
        * [.getPlanarConfig()](#daikon.Image+getPlanarConfig) ⇒ <code>number</code>
        * [.getImageDescription()](#daikon.Image+getImageDescription) ⇒ <code>string</code>
        * [.getDataType()](#daikon.Image+getDataType) ⇒ <code>number</code>
        * [.getEncapsulatedData()](#daikon.Image+getEncapsulatedData) ⇒ [<code>Array.&lt;Tag&gt;</code>](#daikon.Tag)
        * [.getAllInterpretedPrivateData()](#daikon.Image+getAllInterpretedPrivateData) ⇒ <code>string</code>
        * [.toString()](#daikon.Image+toString) ⇒ <code>string</code>
    * [.Parser](#daikon.Parser) : <code>function</code>
        * _instance_
            * [.parse(data)](#daikon.Parser+parse) ⇒ [<code>Image</code>](#daikon.Image) \| <code>null</code>
        * _static_
            * [.verbose](#daikon.Parser.verbose) : <code>boolean</code>
            * [.isMagicCookieFound(data)](#daikon.Parser.isMagicCookieFound) ⇒ <code>boolean</code>
    * [.RLE](#daikon.RLE) : <code>function</code>
        * [.decode(data, littleEndian, numElements)](#daikon.RLE+decode) ⇒ <code>DataView</code>
    * [.Series](#daikon.Series) : <code>function</code>
        * _instance_
            * [.toString()](#daikon.Series+toString) ⇒ <code>string</code>
            * [.getName()](#daikon.Series+getName) ⇒ <code>string</code> \| <code>null</code>
            * [.addImage(image)](#daikon.Series+addImage)
            * [.matchesSeries(image)](#daikon.Series+matchesSeries) ⇒ <code>boolean</code>
            * [.buildSeries()](#daikon.Series+buildSeries)
            * [.concatenateImageData(progressMeter, onFinishedImageRead)](#daikon.Series+concatenateImageData)
        * _static_
            * [.useExplicitOrdering](#daikon.Series.useExplicitOrdering) : <code>boolean</code>
            * [.useExplicitSpacing](#daikon.Series.useExplicitSpacing) : <code>number</code>
            * [.parseImage(data)](#daikon.Series.parseImage) ⇒ [<code>Image</code>](#daikon.Image) \| <code>null</code>
    * [.Siemens](#daikon.Siemens) : <code>function</code>
        * [.readHeader()](#daikon.Siemens+readHeader) ⇒ <code>string</code>
        * [.canRead(group, element)](#daikon.Siemens+canRead) ⇒ <code>boolean</code>
    * [.Tag](#daikon.Tag) : <code>function</code>
        * _instance_
            * [.toString([level], [html])](#daikon.Tag+toString) ⇒ <code>string</code>
            * [.toHTMLString(level)](#daikon.Tag+toHTMLString) ⇒ <code>string</code>
            * [.isTransformSyntax()](#daikon.Tag+isTransformSyntax) ⇒ <code>boolean</code>
            * [.isPixelData()](#daikon.Tag+isPixelData) ⇒ <code>boolean</code>
            * [.isPrivateData()](#daikon.Tag+isPrivateData) ⇒ <code>boolean</code>
            * [.hasInterpretedPrivateData()](#daikon.Tag+hasInterpretedPrivateData) ⇒ <code>boolean</code>
            * [.isSublistItem()](#daikon.Tag+isSublistItem) ⇒ <code>boolean</code>
            * [.isSublistItemDelim()](#daikon.Tag+isSublistItemDelim) ⇒ <code>boolean</code>
            * [.isSequenceDelim()](#daikon.Tag+isSequenceDelim) ⇒ <code>boolean</code>
            * [.isMetaLength()](#daikon.Tag+isMetaLength) ⇒ <code>boolean</code>
        * _static_
            * [.createId(group, element)](#daikon.Tag.createId) ⇒ <code>string</code>

<a name="daikon.Dictionary"></a>

### daikon.Dictionary : <code>Object</code> \| <code>\*</code>
daikon.Dictionary

**Kind**: static property of [<code>daikon</code>](#daikon)  

* [.Dictionary](#daikon.Dictionary) : <code>Object</code> \| <code>\*</code>
    * [.getVR(group, element)](#daikon.Dictionary.getVR) ⇒ <code>string</code>
    * [.getDescription(group, element)](#daikon.Dictionary.getDescription) ⇒ <code>string</code>

<a name="daikon.Dictionary.getVR"></a>

#### Dictionary.getVR(group, element) ⇒ <code>string</code>
Returns the VR for the specified group and element.

**Kind**: static method of [<code>Dictionary</code>](#daikon.Dictionary)  

| Param | Type |
| --- | --- |
| group | <code>number</code> | 
| element | <code>number</code> | 

<a name="daikon.Dictionary.getDescription"></a>

#### Dictionary.getDescription(group, element) ⇒ <code>string</code>
Returns the description for the specified group and element.

**Kind**: static method of [<code>Dictionary</code>](#daikon.Dictionary)  

| Param | Type |
| --- | --- |
| group | <code>number</code> | 
| element | <code>number</code> | 

<a name="daikon.Image"></a>

### daikon.Image : <code>function</code>
The Image constructor.

**Kind**: static property of [<code>daikon</code>](#daikon)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| tags | <code>object</code> | a map of tag id to tag (see daikon.Tag.createId) |
| tagsFlat | <code>object</code> | a flattened map of tags |


* [.Image](#daikon.Image) : <code>function</code>
    * [.getCols()](#daikon.Image+getCols) ⇒ <code>number</code>
    * [.getRows()](#daikon.Image+getRows) ⇒ <code>number</code>
    * [.getSeriesDescription()](#daikon.Image+getSeriesDescription) ⇒ <code>string</code>
    * [.getSeriesInstanceUID()](#daikon.Image+getSeriesInstanceUID) ⇒ <code>string</code>
    * [.getSeriesNumber()](#daikon.Image+getSeriesNumber) ⇒ <code>number</code>
    * [.getEchoNumber()](#daikon.Image+getEchoNumber) ⇒ <code>number</code>
    * [.getImagePosition()](#daikon.Image+getImagePosition) ⇒ <code>Array.&lt;number&gt;</code>
    * [.getImageDirections()](#daikon.Image+getImageDirections) ⇒ <code>Array.&lt;number&gt;</code>
    * [.getImagePositionSliceDir(sliceDir)](#daikon.Image+getImagePositionSliceDir) ⇒ <code>number</code>
    * [.getModality()](#daikon.Image+getModality) ⇒ <code>string</code>
    * [.getSliceLocation()](#daikon.Image+getSliceLocation) ⇒ <code>number</code>
    * [.getSliceLocationVector()](#daikon.Image+getSliceLocationVector) ⇒ <code>Array.&lt;number&gt;</code>
    * [.getImageNumber()](#daikon.Image+getImageNumber) ⇒ <code>number</code>
    * [.getTemporalPosition()](#daikon.Image+getTemporalPosition) ⇒ <code>number</code>
    * [.getTemporalNumber()](#daikon.Image+getTemporalNumber) ⇒ <code>number</code>
    * [.getSliceGap()](#daikon.Image+getSliceGap) ⇒ <code>number</code>
    * [.getSliceThickness()](#daikon.Image+getSliceThickness) ⇒ <code>number</code>
    * [.getImageMax()](#daikon.Image+getImageMax) ⇒ <code>number</code>
    * [.getImageMin()](#daikon.Image+getImageMin) ⇒ <code>number</code>
    * [.getDataScaleSlope()](#daikon.Image+getDataScaleSlope) ⇒ <code>number</code>
    * [.getDataScaleIntercept()](#daikon.Image+getDataScaleIntercept) ⇒ <code>number</code>
    * [.getWindowWidth()](#daikon.Image+getWindowWidth) ⇒ <code>number</code>
    * [.getWindowCenter()](#daikon.Image+getWindowCenter) ⇒ <code>number</code>
    * [.getPixelSpacing()](#daikon.Image+getPixelSpacing) ⇒ <code>Array.&lt;number&gt;</code>
    * [.getImageType()](#daikon.Image+getImageType) ⇒ <code>Array.&lt;string&gt;</code>
    * [.getBitsStored()](#daikon.Image+getBitsStored) ⇒ <code>number</code>
    * [.getBitsAllocated()](#daikon.Image+getBitsAllocated) ⇒ <code>number</code>
    * [.getFrameTime()](#daikon.Image+getFrameTime) ⇒ <code>number</code>
    * [.getAcquisitionMatrix()](#daikon.Image+getAcquisitionMatrix) ⇒ <code>Array.&lt;number&gt;</code>
    * [.getTR()](#daikon.Image+getTR) ⇒ <code>number</code>
    * [.getTag(group, element)](#daikon.Image+getTag) ⇒ [<code>Tag</code>](#daikon.Tag)
    * [.getPixelData()](#daikon.Image+getPixelData) ⇒ [<code>Tag</code>](#daikon.Tag)
    * [.getRawData()](#daikon.Image+getRawData) ⇒ <code>ArrayBuffer</code>
    * [.getInterpretedData(asArray, asObject, frameIndex)](#daikon.Image+getInterpretedData) ⇒ <code>Float32Array</code> \| <code>Array</code> \| <code>object</code>
    * [.hasPixelData()](#daikon.Image+hasPixelData) ⇒ <code>boolean</code>
    * [.getOrientation()](#daikon.Image+getOrientation) ⇒ <code>string</code>
    * [.isMosaic()](#daikon.Image+isMosaic) ⇒ <code>boolean</code>
    * [.isPalette()](#daikon.Image+isPalette) ⇒ <code>boolean</code>
    * [.isCompressed()](#daikon.Image+isCompressed) ⇒ <code>boolean</code>
    * [.isCompressedJPEG()](#daikon.Image+isCompressedJPEG) ⇒ <code>boolean</code>
    * [.isCompressedJPEGLossless()](#daikon.Image+isCompressedJPEGLossless) ⇒ <code>boolean</code>
    * [.isCompressedJPEGBaseline()](#daikon.Image+isCompressedJPEGBaseline) ⇒ <code>boolean</code>
    * [.isCompressedJPEG2000()](#daikon.Image+isCompressedJPEG2000) ⇒ <code>boolean</code>
    * [.isCompressedJPEGLS()](#daikon.Image+isCompressedJPEGLS) ⇒ <code>boolean</code>
    * [.isCompressedRLE()](#daikon.Image+isCompressedRLE) ⇒ <code>boolean</code>
    * [.getNumberOfFrames()](#daikon.Image+getNumberOfFrames) ⇒ <code>number</code>
    * [.getNumberOfSamplesPerPixel()](#daikon.Image+getNumberOfSamplesPerPixel) ⇒ <code>number</code>
    * [.getPixelRepresentation()](#daikon.Image+getPixelRepresentation) ⇒ <code>number</code>
    * [.getPhotometricInterpretation()](#daikon.Image+getPhotometricInterpretation) ⇒ <code>string</code>
    * [.getPatientName()](#daikon.Image+getPatientName) ⇒ <code>string</code>
    * [.getPatientID()](#daikon.Image+getPatientID) ⇒ <code>string</code>
    * [.getStudyTime()](#daikon.Image+getStudyTime) ⇒ <code>string</code>
    * [.getTransferSyntax()](#daikon.Image+getTransferSyntax) ⇒ <code>string</code>
    * [.getStudyDate()](#daikon.Image+getStudyDate) ⇒ <code>string</code>
    * [.getPlanarConfig()](#daikon.Image+getPlanarConfig) ⇒ <code>number</code>
    * [.getImageDescription()](#daikon.Image+getImageDescription) ⇒ <code>string</code>
    * [.getDataType()](#daikon.Image+getDataType) ⇒ <code>number</code>
    * [.getEncapsulatedData()](#daikon.Image+getEncapsulatedData) ⇒ [<code>Array.&lt;Tag&gt;</code>](#daikon.Tag)
    * [.getAllInterpretedPrivateData()](#daikon.Image+getAllInterpretedPrivateData) ⇒ <code>string</code>
    * [.toString()](#daikon.Image+toString) ⇒ <code>string</code>

<a name="daikon.Image+getCols"></a>

#### image.getCols() ⇒ <code>number</code>
Returns the number of columns.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getRows"></a>

#### image.getRows() ⇒ <code>number</code>
Returns the number of rows.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getSeriesDescription"></a>

#### image.getSeriesDescription() ⇒ <code>string</code>
Returns the series description.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getSeriesInstanceUID"></a>

#### image.getSeriesInstanceUID() ⇒ <code>string</code>
Returns the series instance UID.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getSeriesNumber"></a>

#### image.getSeriesNumber() ⇒ <code>number</code>
Returns the series number.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getEchoNumber"></a>

#### image.getEchoNumber() ⇒ <code>number</code>
Returns the echo number.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImagePosition"></a>

#### image.getImagePosition() ⇒ <code>Array.&lt;number&gt;</code>
Returns the image position.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImageDirections"></a>

#### image.getImageDirections() ⇒ <code>Array.&lt;number&gt;</code>
Returns the image axis directions

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImagePositionSliceDir"></a>

#### image.getImagePositionSliceDir(sliceDir) ⇒ <code>number</code>
Returns the image position value by index.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  

| Param | Type | Description |
| --- | --- | --- |
| sliceDir | <code>number</code> | the index |

<a name="daikon.Image+getModality"></a>

#### image.getModality() ⇒ <code>string</code>
Returns the modality

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getSliceLocation"></a>

#### image.getSliceLocation() ⇒ <code>number</code>
Returns the slice location.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getSliceLocationVector"></a>

#### image.getSliceLocationVector() ⇒ <code>Array.&lt;number&gt;</code>
Returns the slice location vector.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImageNumber"></a>

#### image.getImageNumber() ⇒ <code>number</code>
Returns the image number.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getTemporalPosition"></a>

#### image.getTemporalPosition() ⇒ <code>number</code>
Returns the temporal position.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getTemporalNumber"></a>

#### image.getTemporalNumber() ⇒ <code>number</code>
Returns the temporal number.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getSliceGap"></a>

#### image.getSliceGap() ⇒ <code>number</code>
Returns the slice gap.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getSliceThickness"></a>

#### image.getSliceThickness() ⇒ <code>number</code>
Returns the slice thickness.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImageMax"></a>

#### image.getImageMax() ⇒ <code>number</code>
Returns the image maximum.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImageMin"></a>

#### image.getImageMin() ⇒ <code>number</code>
Returns the image minimum.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getDataScaleSlope"></a>

#### image.getDataScaleSlope() ⇒ <code>number</code>
Returns the rescale slope.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getDataScaleIntercept"></a>

#### image.getDataScaleIntercept() ⇒ <code>number</code>
Returns the rescale intercept.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getWindowWidth"></a>

#### image.getWindowWidth() ⇒ <code>number</code>
Returns the window width.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getWindowCenter"></a>

#### image.getWindowCenter() ⇒ <code>number</code>
Returns the window center.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getPixelSpacing"></a>

#### image.getPixelSpacing() ⇒ <code>Array.&lt;number&gt;</code>
Returns the pixel spacing.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImageType"></a>

#### image.getImageType() ⇒ <code>Array.&lt;string&gt;</code>
Returns the image type.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getBitsStored"></a>

#### image.getBitsStored() ⇒ <code>number</code>
Returns the number of bits stored.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getBitsAllocated"></a>

#### image.getBitsAllocated() ⇒ <code>number</code>
Returns the number of bits allocated.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getFrameTime"></a>

#### image.getFrameTime() ⇒ <code>number</code>
Returns the frame time.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getAcquisitionMatrix"></a>

#### image.getAcquisitionMatrix() ⇒ <code>Array.&lt;number&gt;</code>
Returns the acquisition matrix (e.g., "mosaic" data).

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getTR"></a>

#### image.getTR() ⇒ <code>number</code>
Returns the TR.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getTag"></a>

#### image.getTag(group, element) ⇒ [<code>Tag</code>](#daikon.Tag)
Returns a tag matching the specified group and element.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  

| Param | Type |
| --- | --- |
| group | <code>number</code> | 
| element | <code>number</code> | 

<a name="daikon.Image+getPixelData"></a>

#### image.getPixelData() ⇒ [<code>Tag</code>](#daikon.Tag)
Returns the pixel data tag.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getRawData"></a>

#### image.getRawData() ⇒ <code>ArrayBuffer</code>
Returns the raw pixel data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getInterpretedData"></a>

#### image.getInterpretedData(asArray, asObject, frameIndex) ⇒ <code>Float32Array</code> \| <code>Array</code> \| <code>object</code>
Returns interpreted pixel data (considers datatype, byte order, data scales).

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  

| Param | Type | Description |
| --- | --- | --- |
| asArray | <code>boolean</code> | if true, the returned data is a JavaScript Array |
| asObject | <code>boolean</code> | if true, an object is returned with properties: data, min, max, minIndex, maxIndex, numCols, numRows |
| frameIndex | <code>number</code> | if provided, only the desired frame in a multi-frame dataset is returned |

<a name="daikon.Image+hasPixelData"></a>

#### image.hasPixelData() ⇒ <code>boolean</code>
Returns true if pixel data is found.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getOrientation"></a>

#### image.getOrientation() ⇒ <code>string</code>
Returns an orientation string (e.g., XYZ+--).

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isMosaic"></a>

#### image.isMosaic() ⇒ <code>boolean</code>
Returns true if this image is "mosaic".

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isPalette"></a>

#### image.isPalette() ⇒ <code>boolean</code>
Returns true if this image uses palette colors.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isCompressed"></a>

#### image.isCompressed() ⇒ <code>boolean</code>
Returns true if this image stores compressed data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isCompressedJPEG"></a>

#### image.isCompressedJPEG() ⇒ <code>boolean</code>
Returns true if this image stores JPEG data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isCompressedJPEGLossless"></a>

#### image.isCompressedJPEGLossless() ⇒ <code>boolean</code>
Returns true of this image stores lossless JPEG data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isCompressedJPEGBaseline"></a>

#### image.isCompressedJPEGBaseline() ⇒ <code>boolean</code>
Returns true if this image stores baseline JPEG data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isCompressedJPEG2000"></a>

#### image.isCompressedJPEG2000() ⇒ <code>boolean</code>
Returns true if this image stores JPEG2000 data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isCompressedJPEGLS"></a>

#### image.isCompressedJPEGLS() ⇒ <code>boolean</code>
Returns true if this image stores JPEG-LS data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+isCompressedRLE"></a>

#### image.isCompressedRLE() ⇒ <code>boolean</code>
Returns true if this image stores RLE data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getNumberOfFrames"></a>

#### image.getNumberOfFrames() ⇒ <code>number</code>
Returns the number of frames.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getNumberOfSamplesPerPixel"></a>

#### image.getNumberOfSamplesPerPixel() ⇒ <code>number</code>
Returns the number of samples per pixel.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getPixelRepresentation"></a>

#### image.getPixelRepresentation() ⇒ <code>number</code>
Returns the pixel representation.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getPhotometricInterpretation"></a>

#### image.getPhotometricInterpretation() ⇒ <code>string</code>
Returns the photometric interpretation.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getPatientName"></a>

#### image.getPatientName() ⇒ <code>string</code>
Returns the patient name.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getPatientID"></a>

#### image.getPatientID() ⇒ <code>string</code>
Returns the patient ID.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getStudyTime"></a>

#### image.getStudyTime() ⇒ <code>string</code>
Returns the study time.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getTransferSyntax"></a>

#### image.getTransferSyntax() ⇒ <code>string</code>
Returns the transfer syntax.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getStudyDate"></a>

#### image.getStudyDate() ⇒ <code>string</code>
Returns the study date.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getPlanarConfig"></a>

#### image.getPlanarConfig() ⇒ <code>number</code>
Returns the planar configuration.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getImageDescription"></a>

#### image.getImageDescription() ⇒ <code>string</code>
Returns all descriptive info for this image.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getDataType"></a>

#### image.getDataType() ⇒ <code>number</code>
Returns the datatype (e.g., daikon.Image.BYTE_TYPE_INTEGER_UNSIGNED).

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getEncapsulatedData"></a>

#### image.getEncapsulatedData() ⇒ [<code>Array.&lt;Tag&gt;</code>](#daikon.Tag)
Returns encapsulated data tags.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+getAllInterpretedPrivateData"></a>

#### image.getAllInterpretedPrivateData() ⇒ <code>string</code>
Returns a string of interpreted private data.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Image+toString"></a>

#### image.toString() ⇒ <code>string</code>
Returns a string representation of this image.

**Kind**: instance method of [<code>Image</code>](#daikon.Image)  
<a name="daikon.Parser"></a>

### daikon.Parser : <code>function</code>
The Parser constructor.

**Kind**: static property of [<code>daikon</code>](#daikon)  
**Properties**

| Name | Type |
| --- | --- |
| explicit | <code>boolean</code> | 
| littleEndian | <code>boolean</code> | 


* [.Parser](#daikon.Parser) : <code>function</code>
    * _instance_
        * [.parse(data)](#daikon.Parser+parse) ⇒ [<code>Image</code>](#daikon.Image) \| <code>null</code>
    * _static_
        * [.verbose](#daikon.Parser.verbose) : <code>boolean</code>
        * [.isMagicCookieFound(data)](#daikon.Parser.isMagicCookieFound) ⇒ <code>boolean</code>

<a name="daikon.Parser+parse"></a>

#### parser.parse(data) ⇒ [<code>Image</code>](#daikon.Image) \| <code>null</code>
Parses this data and returns an image object.

**Kind**: instance method of [<code>Parser</code>](#daikon.Parser)  

| Param | Type |
| --- | --- |
| data | <code>DataView</code> | 

<a name="daikon.Parser.verbose"></a>

#### Parser.verbose : <code>boolean</code>
Global property to output string representation of tags as they are parsed.

**Kind**: static property of [<code>Parser</code>](#daikon.Parser)  
<a name="daikon.Parser.isMagicCookieFound"></a>

#### Parser.isMagicCookieFound(data) ⇒ <code>boolean</code>
Returns true if the DICOM magic cookie is found.

**Kind**: static method of [<code>Parser</code>](#daikon.Parser)  

| Param | Type |
| --- | --- |
| data | <code>DataView</code> | 

<a name="daikon.RLE"></a>

### daikon.RLE : <code>function</code>
The RLE constructor.

**Kind**: static property of [<code>daikon</code>](#daikon)  
<a name="daikon.RLE+decode"></a>

#### rlE.decode(data, littleEndian, numElements) ⇒ <code>DataView</code>
Decodes the RLE data.

**Kind**: instance method of [<code>RLE</code>](#daikon.RLE)  

| Param | Type |
| --- | --- |
| data | <code>ArrayBuffer</code> | 
| littleEndian | <code>boolean</code> | 
| numElements | <code>number</code> | 

<a name="daikon.Series"></a>

### daikon.Series : <code>function</code>
The Series constructor.

**Kind**: static property of [<code>daikon</code>](#daikon)  
**Properties**

| Name | Type |
| --- | --- |
| images | [<code>Array.&lt;Image&gt;</code>](#daikon.Image) | 


* [.Series](#daikon.Series) : <code>function</code>
    * _instance_
        * [.toString()](#daikon.Series+toString) ⇒ <code>string</code>
        * [.getName()](#daikon.Series+getName) ⇒ <code>string</code> \| <code>null</code>
        * [.addImage(image)](#daikon.Series+addImage)
        * [.matchesSeries(image)](#daikon.Series+matchesSeries) ⇒ <code>boolean</code>
        * [.buildSeries()](#daikon.Series+buildSeries)
        * [.concatenateImageData(progressMeter, onFinishedImageRead)](#daikon.Series+concatenateImageData)
    * _static_
        * [.useExplicitOrdering](#daikon.Series.useExplicitOrdering) : <code>boolean</code>
        * [.useExplicitSpacing](#daikon.Series.useExplicitSpacing) : <code>number</code>
        * [.parseImage(data)](#daikon.Series.parseImage) ⇒ [<code>Image</code>](#daikon.Image) \| <code>null</code>

<a name="daikon.Series+toString"></a>

#### series.toString() ⇒ <code>string</code>
Returns the series ID.

**Kind**: instance method of [<code>Series</code>](#daikon.Series)  
<a name="daikon.Series+getName"></a>

#### series.getName() ⇒ <code>string</code> \| <code>null</code>
Returns a nice name for the series.

**Kind**: instance method of [<code>Series</code>](#daikon.Series)  
<a name="daikon.Series+addImage"></a>

#### series.addImage(image)
Adds an image to the series.

**Kind**: instance method of [<code>Series</code>](#daikon.Series)  

| Param | Type |
| --- | --- |
| image | [<code>Image</code>](#daikon.Image) | 

<a name="daikon.Series+matchesSeries"></a>

#### series.matchesSeries(image) ⇒ <code>boolean</code>
Returns true if the specified image is part of the series (or if no images are yet part of the series).

**Kind**: instance method of [<code>Series</code>](#daikon.Series)  

| Param | Type |
| --- | --- |
| image | [<code>Image</code>](#daikon.Image) | 

<a name="daikon.Series+buildSeries"></a>

#### series.buildSeries()
Orders and organizes the images in this series.

**Kind**: instance method of [<code>Series</code>](#daikon.Series)  
<a name="daikon.Series+concatenateImageData"></a>

#### series.concatenateImageData(progressMeter, onFinishedImageRead)
Concatenates image data (asynchronously).

**Kind**: instance method of [<code>Series</code>](#daikon.Series)  

| Param | Type | Description |
| --- | --- | --- |
| progressMeter | <code>object</code> | - the object must have a drawProgress(percent, label) function [e.g., drawProgress(.5, "Loading...")] |
| onFinishedImageRead | <code>function</code> | - callback |

<a name="daikon.Series.useExplicitOrdering"></a>

#### Series.useExplicitOrdering : <code>boolean</code>
True to keep original order of images, ignoring metadata-based ordering.

**Kind**: static property of [<code>Series</code>](#daikon.Series)  
<a name="daikon.Series.useExplicitSpacing"></a>

#### Series.useExplicitSpacing : <code>number</code>
A hint to software to use this explicit distance (mm) between slices (see daikon.Series.useExplicitOrdering)

**Kind**: static property of [<code>Series</code>](#daikon.Series)  
<a name="daikon.Series.parseImage"></a>

#### Series.parseImage(data) ⇒ [<code>Image</code>](#daikon.Image) \| <code>null</code>
Parses the DICOM header and return an image object.

**Kind**: static method of [<code>Series</code>](#daikon.Series)  

| Param | Type |
| --- | --- |
| data | <code>DataView</code> | 

<a name="daikon.Siemens"></a>

### daikon.Siemens : <code>function</code>
The Siemens constructor.

**Kind**: static property of [<code>daikon</code>](#daikon)  
**Params**: <code>ArrayBuffer</code> buffer  

* [.Siemens](#daikon.Siemens) : <code>function</code>
    * [.readHeader()](#daikon.Siemens+readHeader) ⇒ <code>string</code>
    * [.canRead(group, element)](#daikon.Siemens+canRead) ⇒ <code>boolean</code>

<a name="daikon.Siemens+readHeader"></a>

#### siemens.readHeader() ⇒ <code>string</code>
Reads the Siemens header.  (See http://nipy.org/nibabel/dicom/siemens_csa.html)

**Kind**: instance method of [<code>Siemens</code>](#daikon.Siemens)  
<a name="daikon.Siemens+canRead"></a>

#### siemens.canRead(group, element) ⇒ <code>boolean</code>
Returns true if the specified group and element indicate this tag can be read.

**Kind**: instance method of [<code>Siemens</code>](#daikon.Siemens)  

| Param | Type |
| --- | --- |
| group | <code>number</code> | 
| element | <code>number</code> | 

<a name="daikon.Tag"></a>

### daikon.Tag : <code>function</code>
The Tag constuctor.

**Kind**: static property of [<code>daikon</code>](#daikon)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| group | <code>number</code> |  |
| element | <code>number</code> |  |
| vr | <code>string</code> |  |
| offsetStart | <code>number</code> |  |
| offsetValue | <code>number</code> |  |
| offsetEnd | <code>number</code> |  |
| sublist | <code>boolean</code> | true if this tag is a sublist |
| value | <code>number</code> \| <code>Array.&lt;number&gt;</code> \| <code>string</code> \| <code>Array.&lt;string&gt;</code> \| <code>object</code> |  |


* [.Tag](#daikon.Tag) : <code>function</code>
    * _instance_
        * [.toString([level], [html])](#daikon.Tag+toString) ⇒ <code>string</code>
        * [.toHTMLString(level)](#daikon.Tag+toHTMLString) ⇒ <code>string</code>
        * [.isTransformSyntax()](#daikon.Tag+isTransformSyntax) ⇒ <code>boolean</code>
        * [.isPixelData()](#daikon.Tag+isPixelData) ⇒ <code>boolean</code>
        * [.isPrivateData()](#daikon.Tag+isPrivateData) ⇒ <code>boolean</code>
        * [.hasInterpretedPrivateData()](#daikon.Tag+hasInterpretedPrivateData) ⇒ <code>boolean</code>
        * [.isSublistItem()](#daikon.Tag+isSublistItem) ⇒ <code>boolean</code>
        * [.isSublistItemDelim()](#daikon.Tag+isSublistItemDelim) ⇒ <code>boolean</code>
        * [.isSequenceDelim()](#daikon.Tag+isSequenceDelim) ⇒ <code>boolean</code>
        * [.isMetaLength()](#daikon.Tag+isMetaLength) ⇒ <code>boolean</code>
    * _static_
        * [.createId(group, element)](#daikon.Tag.createId) ⇒ <code>string</code>

<a name="daikon.Tag+toString"></a>

#### tag.toString([level], [html]) ⇒ <code>string</code>
Returns a string representation of this tag.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  

| Param | Type | Description |
| --- | --- | --- |
| [level] | <code>number</code> | the indentation level |
| [html] | <code>boolean</code> |  |

<a name="daikon.Tag+toHTMLString"></a>

#### tag.toHTMLString(level) ⇒ <code>string</code>
Returns an HTML string representation of this tag.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  

| Param | Type | Description |
| --- | --- | --- |
| level | <code>number</code> | the indentation level |

<a name="daikon.Tag+isTransformSyntax"></a>

#### tag.isTransformSyntax() ⇒ <code>boolean</code>
Returns true if this is the transform syntax tag.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag+isPixelData"></a>

#### tag.isPixelData() ⇒ <code>boolean</code>
Returns true if this is the pixel data tag.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag+isPrivateData"></a>

#### tag.isPrivateData() ⇒ <code>boolean</code>
Returns true if this tag contains private data.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag+hasInterpretedPrivateData"></a>

#### tag.hasInterpretedPrivateData() ⇒ <code>boolean</code>
Returns true if this tag contains private data that can be read.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag+isSublistItem"></a>

#### tag.isSublistItem() ⇒ <code>boolean</code>
Returns true if this tag is a sublist item.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag+isSublistItemDelim"></a>

#### tag.isSublistItemDelim() ⇒ <code>boolean</code>
Returns true if this tag is a sublist item delimiter.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag+isSequenceDelim"></a>

#### tag.isSequenceDelim() ⇒ <code>boolean</code>
Returns true if this tag is a sequence delimiter.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag+isMetaLength"></a>

#### tag.isMetaLength() ⇒ <code>boolean</code>
Returns true if this is a meta length tag.

**Kind**: instance method of [<code>Tag</code>](#daikon.Tag)  
<a name="daikon.Tag.createId"></a>

#### Tag.createId(group, element) ⇒ <code>string</code>
Create an ID string based on the specified group and element

**Kind**: static method of [<code>Tag</code>](#daikon.Tag)  

| Param | Type |
| --- | --- |
| group | <code>number</code> | 
| element | <code>number</code> | 

