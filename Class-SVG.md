<a name="svg"></a>
Full name:     **\SKien\SVGCreator\SVG**    
Parent class:    **[\SKien\SVGCreator\SVGElement](./Class-SVGElement)**  

---

### Class to maintain the root element of a SVG image.

An instance of this class can be used to
- generate a '*.svg' image file using the `save()` method.
- for direct output including appropriate http header using the `output()` method.
- embedd it into another svg image using the `add()` method of the image where to embed.
- directly insert the resulting code in html code using the `getSVG()` method.

To get a more readable output, the 'pretty output' can be enabled.




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="align_start">`ALIGN_START`|valid values for Text align|
|<a name="align_middle">`ALIGN_MIDDLE`||
|<a name="align_end">`ALIGN_END`||
|<a name="valign_auto">`VALIGN_AUTO`|valid values for Text vertical align|
|<a name="valign_middle">`VALIGN_MIDDLE`||
|<a name="valign_hanging">`VALIGN_HANGING`||
|<a name="length_adjust_spacing">`LENGTH_ADJUST_SPACING`|lengthAdjust: only the spacing between the glyphs is adjusted|
|<a name="length_adjust_spacing_and_glyphs">`LENGTH_ADJUST_SPACING_AND_GLYPHS`|lengthAdjust: spacing and the glyphs are adjusted|
|<a name="render_left">`RENDER_LEFT`|Renders the text at the left side of the path|
|<a name="render_right">`RENDER_RIGHT`|Renders the text at the left right of the path|
|<a name="method_align">`METHOD_ALIGN`|Valid values for the method to use to render individual glyphs along a path|
|<a name="method_stretch">`METHOD_STRETCH`||
|<a name="glyph_spacing_auto">`GLYPH_SPACING_AUTO`|Valid values how the space between glyphs should be handled|
|<a name="glyph_spacing_exact">`GLYPH_SPACING_EXACT`||



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates a SVG root element.|
| [addDef](#adddef) |Adds a element to the image definitions (`defs`).|
| [addFilter](#addfilter) |Adds a filter to the SVG defs.|
| [addGradient](#addgradient) |Adds a gradient to the SVG defs.|
| [addMarker](#addmarker) |Adds a marker to the SVG defs.|
| [addStyleDef](#addstyledef) |Adds global style to the image.|
| [addSymbol](#addsymbol) |Adds a symbol to the SVG defs.|
| [buildDOM](#builddom) |Creates a DOM document containing the svg definitions.|
| [buildID](#buildid) |Builds an unique ID for the requested element.|
| [getSVG](#getsvg) |Gets the SVG - source as string.|
| [isPrettyOutput](#isprettyoutput) |Gets the 'pretty output' mode.|
| [output](#output) |Outputs the image preceeded by the HTTP header.|
| [save](#save) |Saves the image to a file with the given filename on the server.|
| [setPrettyOutput](#setprettyoutput) |Sets or resets the 'pretty output' mode.|
| [setSize](#setsize) |Sets the size of the image.|
|**Inherited methods**| |
| [add](#add) |Adds any child element to this element.|
| [addComment](#addcomment) |Adds a comment to the image.|
| [addStyle](#addstyle) |Adds the specified style property.|
| [addTransformation](#addtransformation) |Adds the requested transformation.|
| [appendToDOM](#appendtodom) |Creates a DOM element and append it to the requested parent node.|
| [flipHorz](#fliphorz) |Flips the element horizontal.|
| [flipVert](#flipvert) |Flips the element vertical.|
| [fromPolar](#frompolar) |Conversion from a given point in polar coordinates into the cartesian coordinate system.|
| [getAttribute](#getattribute) |Gets any attribute.|
| [getChildByName](#getchildbyname) |Gets the first child element having the requested name.|
| [getID](#getid) |Returns the 'id' attribute.|
| [getName](#getname) |Returns the current element name.|
| [getStyle](#getstyle) |Gets the requested style.|
| [getValue](#getvalue) |Returns the current element value.|
| [hasAttribute](#hasattribute) |Checks, if the requested attribute exists.|
| [matrix](#matrix) |Specifies a transformation in the form of a transformation matrix of six values.|
| [rotate](#rotate) |Rotates the element by degrees.|
| [scale](#scale) |Scales the object by x and y.|
| [setAttribute](#setattribute) |Sets any attribute.|
| [setClass](#setclass) |Sets the 'class' attribute.|
| [setClipPath](#setclippath) |Sets a clipppath to the element.|
| [setDashArray](#setdasharray) |Sets the 'stroke-dasharray' attribute to define the stroke pattern.|
| [setFillColor](#setfillcolor) |Sets the 'fill' attribute.|
| [setFilter](#setfilter) |Sets a filter.|
| [setGradient](#setgradient) |Sets a gradient.|
| [setID](#setid) |Sets the 'id' attribute.|
| [setLanguage](#setlanguage) |Sets the language(s), this element is intended for.|
| [setPos](#setpos) |Sets the size of the element.|
| [setPreserveAspectRatio](#setpreserveaspectratio) |Sets the way, how the element is scaled.|
| [setRoot](#setroot) |Sets the root element of the image.|
| [setSize](#setsize) |Sets the size of the element.|
| [setStrokeColor](#setstrokecolor) |Sets the 'fill' attribute.|
| [setStrokeWidth](#setstrokewidth) |Sets the 'stroke-width' attribute.|
| [setStyle](#setstyle) |Sets a style definition.|
| [setStyleOrClass](#setstyleorclass) |Sets either the class or style of the element.|
| [setTitle](#settitle) |Adds an optional title to the element.|
| [setTransformOrigin](#settransformorigin) |Sets the origin for an item's transformations.|
| [setValue](#setvalue) |Sets the element value.|
| [setViewbox](#setviewbox) |Sets the viewbox for the image.|
| [skewX](#skewx) |Skews the element along the x axis by a degree.|
| [skewY](#skewy) |Skews the element along the y axis by a degree.|
| [translate](#translate) |Moves the object by x and y.|
| [use](#use) |Inserts a child element by using (duplicating) the referenced element.|

## Methods

### __construct
Creates a SVG root element.


```php
public SVG::__construct(bool $bIsRoot = true)
```
The svg element is a container that defines a new coordinate system and viewport.
It is used as the outermost element of SVG documents (*-> the root*), but it can
also be used to embed an SVG fragment inside an SVG or HTML document.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bIsRoot` | **bool**  | element is the root element of an image. |


[[go to top]](#svg)

---
### addDef
Adds a element to the image definitions (`defs`).


```php
public SVG::addDef(\SKien\SVGCreator\SVGElement $oElement) : \SKien\SVGCreator\SVGElement

```
If the element has no ID set so far, an unique id for the element type is
generated and set.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oElement` | **\SKien\SVGCreator\SVGElement**  | the element to add |

**Return Type:** *\SKien\SVGCreator\SVGElement*



[[go to top]](#svg)

---
### addFilter
Adds a filter to the SVG defs.


```php
public SVG::addFilter(\SKien\SVGCreator\Filter\SVGFilter $oFilter) : \SKien\SVGCreator\Filter\SVGFilter

```
> This method directly calls `addDef()` and  only exist for typesafe returning
> of the added filter.
> It allows typesafe codesnipets like
<pre>
  $oFilter = $oSVG->addFilter(new SVGSaturationFilter(0.5));
  $oCircle = $oSVG->add(new Circle(100, 100, 50));
  $oCircle->setFilter($oFilter);
</pre>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oFilter` | **\SKien\SVGCreator\Filter\SVGFilter**  |  |

**Return Type:** *\SKien\SVGCreator\Filter\SVGFilter*



[[go to top]](#svg)

---
### addGradient
Adds a gradient to the SVG defs.


```php
public SVG::addGradient(\SKien\SVGCreator\Gradients\SVGGradient $oGradient) : \SKien\SVGCreator\Gradients\SVGGradient

```
> This method directly calls `addDef()` and  only exist for typesafe returning
> of the added gradient. <br>
> It allows typesafe codesnipets like
<pre>
  $oGradient = $oSVG->addGradient(new SVGSimpleGradient('red', 'yellow', SVGSimpleGradient::LINEAR_HORZ));
  $oCircle = $oSVG->add(new Circle(100, 100, 50));
  $oCircle->setGradient($oGradient);
</pre>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oGradient` | **\SKien\SVGCreator\Gradients\SVGGradient**  |  |

**Return Type:** *\SKien\SVGCreator\Gradients\SVGGradient*



[[go to top]](#svg)

---
### addMarker
Adds a marker to the SVG defs.


```php
public SVG::addMarker(\SKien\SVGCreator\Marker\SVGMarker $oMarker) : \SKien\SVGCreator\Marker\SVGMarker

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oMarker` | **\SKien\SVGCreator\Marker\SVGMarker**  |  |

**Return Type:** *\SKien\SVGCreator\Marker\SVGMarker*



[[go to top]](#svg)

---
### addStyleDef
Adds global style to the image.


```php
public SVG::addStyleDef(string $strStyleDef, string $strMedia = null) : void

```
A style element allows style sheets to be embedded directly within SVG content. <br>
> **Note:** <br>
> SVG's style element has the same attributes as the corresponding element in HTML

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyleDef` | **string**  | content of the stylesheet |
| `strMedia` | **string**  | an optional media query |


**See Also:**
- <a target="_blank" href="ht">ht</a> 

[[go to top]](#svg)

---
### addSymbol
Adds a symbol to the SVG defs.


```php
public SVG::addSymbol(\SKien\SVGCreator\SVGSymbol $oSymbol) : \SKien\SVGCreator\SVGSymbol

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oSymbol` | **\SKien\SVGCreator\SVGSymbol**  |  |

**Return Type:** *\SKien\SVGCreator\SVGSymbol*



[[go to top]](#svg)

---
### buildDOM
Creates a DOM document containing the svg definitions.


```php
public SVG::buildDOM() : \DOMDocument

```



**Return Type:** *\DOMDocument*



[[go to top]](#svg)

---
### buildID
Builds an unique ID for the requested element.


```php
public SVG::buildID(string $strElement) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strElement` | **string**  |  |

**Return Type:** *string*



[[go to top]](#svg)

---
### getSVG
Gets the SVG - source as string.


```php
public SVG::getSVG() : string

```



**Return Type:** *string*



[[go to top]](#svg)

---
### isPrettyOutput
Gets the 'pretty output' mode.


```php
public SVG::isPrettyOutput() : bool

```



**Return Type:** *bool*



[[go to top]](#svg)

---
### output
Outputs the image preceeded by the HTTP header.


```php
public SVG::output(string $strFilename = null) : void

```
If a filename is provided, the `Content-Disposition: attachment` header is
added that forcees the browser to display the 'file save' dialog to download
the generated image file.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  | optional filename to force the browser to show the download dialog |


[[go to top]](#svg)

---
### save
Saves the image to a file with the given filename on the server.


```php
public SVG::save(string $strFilename) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |


[[go to top]](#svg)

---
### setPrettyOutput
Sets or resets the 'pretty output' mode.


```php
public SVG::setPrettyOutput(bool $bPretty) : void

```
If the 'pretty output' mode is enabled, the resulting SVG image is formatted
for better human readability and comments are inserted. If the mode is
deactivate (default), white spaces are preserved and no comments are included.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bPretty` | **bool**  | set or reset the 'pretty output' mode |


[[go to top]](#svg)

---
### setSize
Sets the size of the image.


```php
public SVG::setSize(string|float $width, string|float $height) : void

```
> **Note:** <br>
> In an HTML document if both the viewBox and width attributes are omitted,
> the svg element will be rendered with a width of 300px.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `width` | **string &#124; float**  |  |
| `height` | **string &#124; float**  |  |


[[go to top]](#svg)

---


## Inherited methods

### add
Adds any child element to this element.


```php
public SVGElement::add(\SKien\SVGCreator\SVGElement $oElement) : \SKien\SVGCreator\SVGElement

```
If an own valid root is set, it is passed to the new child element.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oElement` | **\SKien\SVGCreator\SVGElement**  | element to add |

**Return Type:** *\SKien\SVGCreator\SVGElement*

added element

[[go to top]](#svg)

---
### addComment
Adds a comment to the image.


```php
public SVGElement::addComment(string $strComment) : void

```
When building the DOM, comments are only added, if the `bPrettyOutput` for
the image is set to true.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strComment` | **string**  | comment to add |


[[go to top]](#svg)

---
### addStyle
Adds the specified style property.


```php
public SVGElement::addStyle(string $strName, float|string $value) : void

```
Numeric values will be converted to strings.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | name of the property to set |
| `value` | **float &#124; string**  | value of the property to set |


[[go to top]](#svg)

---
### addTransformation
Adds the requested transformation.


```php
public SVGAttributesTrait::addTransformation(string $strTransform) : void

```
Multiple transformations can be combined just by concatenate them separated by
a blank.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTransform` | **string**  |  |


[[go to top]](#svg)

---
### appendToDOM
Creates a DOM element and append it to the requested parent node.


```php
public SVGElement::appendToDOM(\DOMNode $oParent) : \DOMNode|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oParent` | **\DOMNode**  | the parent node to append the created node |

**Return Type:** *\DOMNode|false*

the created node

[[go to top]](#svg)

---
### flipHorz
Flips the element horizontal.


```php
public SVGAttributesTrait::flipHorz(float|string $xOrg = null, float|string $yOrg = null) : void

```
Note that the element is also moved by the horizontal flipping. Therefore it
is recommended  to set the X-origin of the transformation to the center of the
element to be mirrored.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `xOrg` | **float &#124; string**  | x-position of the transformation origin |
| `yOrg` | **float &#124; string**  | y-position of the transformation origin |


**See Also:**
- [\SKien\SVGCreator\setTransformOrigin()](Class-setTransformOrigin())
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale</a> 

[[go to top]](#svg)

---
### flipVert
Flips the element vertical.


```php
public SVGAttributesTrait::flipVert(float|string $xOrg = null, float|string $yOrg = null) : void

```
Note that the element is also moved by the horizontal flipping. Therefore it
is recommended  to set the Y-origin of the transformation to the center of the
element to be mirrored.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `xOrg` | **float &#124; string**  | x-position of the transformation origin |
| `yOrg` | **float &#124; string**  | y-position of the transformation origin |


**See Also:**
- [\SKien\SVGCreator\SVGAttributesTrait::setTransformOrigin()](Class-SVGAttributesTrait#settransformorigin)
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale</a> 

[[go to top]](#svg)

---
### fromPolar
Conversion from a given point in polar coordinates into the cartesian coordinate system.


```php
public SVGElement::fromPolar(float $r, float $degrees) : float[]

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `r` | **float**  |  |
| `degrees` | **float**  |  |

**Return Type:** *float[]*



[[go to top]](#svg)

---
### getAttribute
Gets any attribute.


```php
public SVGAttributesTrait::getAttribute(string $strName) : string

```
For not existing attributes, this method returns an empty string.
Use `self::hasAttribute()` to check, if an attribute has been set so far or not.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |

**Return Type:** *string*



[[go to top]](#svg)

---
### getChildByName
Gets the first child element having the requested name.


```php
public SVGElement::getChildByName(string $strName) : \SKien\SVGCreator\SVGElement|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |

**Return Type:** *\SKien\SVGCreator\SVGElement|false*



[[go to top]](#svg)

---
### getID
Returns the 'id' attribute.


```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svg)

---
### getName
Returns the current element name.


```php
public SVGElement::getName() : string

```



**Return Type:** *string*



[[go to top]](#svg)

---
### getStyle
Gets the requested style.


```php
public SVGElement::getStyle(string $strName = null) : string

```
Gets the requested style. If a specific property is requested by name, the value
of this property is returned, otherwise, the whole style definition is returned.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  | name of the property to get or `null` for whole style definition |

**Return Type:** *string*

value of the property or the whole style definition

[[go to top]](#svg)

---
### getValue
Returns the current element value.


```php
public SVGElement::getValue() : string

```



**Return Type:** *string*



[[go to top]](#svg)

---
### hasAttribute
Checks, if the requested attribute exists.


```php
public SVGAttributesTrait::hasAttribute(string $strName) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |

**Return Type:** *bool*



[[go to top]](#svg)

---
### matrix
Specifies a transformation in the form of a transformation matrix of six values.


```php
public SVGAttributesTrait::matrix((float|string)[]|string $matrix, float|string $xOrg = null, float|string $yOrg = null) : void

```
The matrix(a,b,c,d,e,f) is equivalent to applying the transformation matrix:
<pre>
    [a, c, e]
    [b, d, f]
    [0, 0, 1]
</pre>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `matrix` | **(float &#124; string)[] &#124; string**  |  |
| `xOrg` | **float &#124; string**  |  |
| `yOrg` | **float &#124; string**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#matrix">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#matrix</a> 

[[go to top]](#svg)

---
### rotate
Rotates the element by degrees.


```php
public SVGAttributesTrait::rotate(float $degree, float|string $xOrg = null, float|string $yOrg = null) : void

```
The origin around which the element is rotated by default is the top left
corner (x=0, y=0).
By specifying xOrg and yOrg, the element can be rotated around any other point.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `degree` | **float**  |  |
| `xOrg` | **float &#124; string**  | x-position of the transformation origin |
| `yOrg` | **float &#124; string**  | y-position of the transformation origin |


**See Also:**
- [\SKien\SVGCreator\SVGAttributesTrait::setTransformOrigin()](Class-SVGAttributesTrait#settransformorigin)

[[go to top]](#svg)

---
### scale
Scales the object by x and y.


```php
public SVGAttributesTrait::scale(float $x, float $y = null, float|string $xOrg = null, float|string $yOrg = null) : void

```
If `y` is not provided, it is set to be equal to `x`.
Be aware that scaling will additionally move the element if the top left
corner (in the element context - SVG or group) is different from 0, 0.
<pre>
rect(100, 100, 200, 50);
scale(2, 0);
// results in
rect(200, 200, 400, 100);
</pre>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |
| `xOrg` | **float &#124; string**  | x-position of the transformation origin |
| `yOrg` | **float &#124; string**  | y-position of the transformation origin |


**See Also:**
- [\SKien\SVGCreator\setTransformOrigin()](Class-setTransformOrigin())
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale</a> 

[[go to top]](#svg)

---
### setAttribute
Sets any attribute.


```php
public SVGAttributesTrait::setAttribute(string $strName, mixed $value, bool $bUnset = false) : void

```
In case of a '**null**' `$value`, the `$bUnset` controls the behaviour: <br>
`$bUnset == true`:   if the attribute already existst, it is removed <br>
`$bUnset == false`:  the attribute will not be set nor created

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `value` | **mixed**  |  |
| `bUnset` | **bool**  |  |


[[go to top]](#svg)

---
### setClass
Sets the 'class' attribute.


```php
public SVGAttributesTrait::setClass(string $strClass) : void

```
The class have to be defined inside of a style definition using the
`SVG::addStyleDef()` method.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string**  |  |


**See Also:**
- [\SKien\SVGCreator\SVG::addStyleDef()](Class-SVG#addstyledef)

[[go to top]](#svg)

---
### setClipPath
Sets a clipppath to the element.


```php
public SVGAttributesTrait::setClipPath(string|\SKien\SVGCreator\SVGElement $id) : void

```
To define a clippath, just create a `SVGElement('clipPath')` and add
the elements/shapes that defines the path.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\SVGElement**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/clipPath">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/clipPath</a> 

[[go to top]](#svg)

---
### setDashArray
Sets the 'stroke-dasharray' attribute to define the stroke pattern.


```php
public SVGAttributesTrait::setDashArray(string|(float|string)[] $dashArray) : void

```
The stroke array consists of any number of values. The dash and gap are drawn
alternately, each using the next value from the array. After the last value
it starts again from the beginning. <br>
If only one value is specified, line and gap have the same length.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dashArray` | **string &#124; (float &#124; string)[]**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/stroke-dasharray">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/stroke-dasharray</a> 

[[go to top]](#svg)

---
### setFillColor
Sets the 'fill' attribute.


```php
public SVGAttributesTrait::setFillColor(string $strFillColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFillColor` | **string**  | Can be any valid CSS color def. ('#RGB' &#124; '#RRGGBB' &#124; '#RRGGBBAA', 'colorname') |


[[go to top]](#svg)

---
### setFilter
Sets a filter.


```php
public SVGAttributesTrait::setFilter(string|\SKien\SVGCreator\Filter\SVGFilter $id) : void

```
The Filter ahve to be set to the SVG using the `SVG::addFilter` method.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Filter\SVGFilter**  |  |


[[go to top]](#svg)

---
### setGradient
Sets a gradient.


```php
public SVGAttributesTrait::setGradient(string|\SKien\SVGCreator\Gradients\SVGGradient $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Gradients\SVGGradient**  |  |


[[go to top]](#svg)

---
### setID
Sets the 'id' attribute.


```php
public SVGAttributesTrait::setID(string $strID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string**  |  |


[[go to top]](#svg)

---
### setLanguage
Sets the language(s), this element is intended for.


```php
public SVGAttributesTrait::setLanguage(string $strLang) : void

```
The property has only effact, if the element is a child of a `switch` element!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLang` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/systemLanguage">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/systemLanguage</a> 

[[go to top]](#svg)

---
### setPos
Sets the size of the element.


```php
public SVGAttributesTrait::setPos(float|string $x, float|string $y) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float &#124; string**  |  |
| `y` | **float &#124; string**  |  |


[[go to top]](#svg)

---
### setPreserveAspectRatio
Sets the way, how the element is scaled.


```php
public SVGAttributesTrait::setPreserveAspectRatio(string|float $preserve) : void

```
By default the aspect-ratio of the source is kept and is fit and centered
inside the given rect. <br>
The position inside the given rect can be set:
- 'xMinYMin': top-left
- 'xMinYMid': center-left
- 'xMinYMax': bottom-left
- 'xMidYMin': top-center
- 'xMidYMid': center-center
- 'xMidYMax': bottom-center
- 'xMaxYMin': top-right
- 'xMaxYMid': center-right
- 'xMaxYMax': bottom-right
or the width and height of the source is stretched to the given rect, if
the `preserveAspectRatio`value is set to 'none'

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `preserve` | **string &#124; float**  |  |


[[go to top]](#svg)

---
### setRoot
Sets the root element of the image.


```php
public SVGElement::setRoot(\SKien\SVGCreator\SVG $oRoot) : void

```
The root element represents the `[svg]` root node of the SVG defiition.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oRoot` | **\SKien\SVGCreator\SVG**  | the root of the SVG image |


[[go to top]](#svg)

---
### setSize
Sets the size of the element.


```php
public SVGAttributesTrait::setSize(float|string $width, float|string $height) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `width` | **float &#124; string**  |  |
| `height` | **float &#124; string**  |  |


[[go to top]](#svg)

---
### setStrokeColor
Sets the 'fill' attribute.


```php
public SVGAttributesTrait::setStrokeColor(string $strStrokeColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStrokeColor` | **string**  | Can be any valid CSS color def. ('#RGB' &#124; '#RRGGBB' &#124; '#RRGGBBAA', 'colorname') |


[[go to top]](#svg)

---
### setStrokeWidth
Sets the 'stroke-width' attribute.


```php
public SVGAttributesTrait::setStrokeWidth(float $fltStrokeWidth) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltStrokeWidth` | **float**  |  |


[[go to top]](#svg)

---
### setStyle
Sets a style definition.


```php
public SVGElement::setStyle(string $strStyle) : void

```
The definition can contain one or more style properties (separated by a semicolon ';')
in CSS notation:
<pre>
propertyName1: propertyValue1; propertyName2: propertyValue2;
</pre>
If a specified property already exists in the elements styles, the existing value is
overwritten. Other properties not included in this definition will not be touched!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyle` | **string**  | style definition |


[[go to top]](#svg)

---
### setStyleOrClass
Sets either the class or style of the element.


```php
public SVGElement::setStyleOrClass(string $strStyleOrClass) : void

```
If the parameter contains at least one ":", it is seen as a style definition,
otherwise the value is treated as a class name.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyleOrClass` | **string**  | style definition or classname |


[[go to top]](#svg)

---
### setTitle
Adds an optional title to the element.


```php
public SVGElement::setTitle(string $strTitle) : void

```
The title will not be rendered as part of the image

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTitle` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/title">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/title</a> 

[[go to top]](#svg)

---
### setTransformOrigin
Sets the origin for an item's transformations.


```php
public SVGAttributesTrait::setTransformOrigin(float|string $xOrg = null, float|string $yOrg = null) : void

```
By default, the origin from which the element is transformed is the upper
left corner of the context to which the element belongs (SVG, group). <br>
> Exception ist the root &lt;svg&gt; element and &lt;svg&gt; elements that are a direct
  child of a `foreignObject` whose transform-origin is 50% 50%. <br>
By specifying xOrg and yOrg, the element can be transformed relative to any
other point. <br>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `xOrg` | **float &#124; string**  | x-position of the transformation origin |
| `yOrg` | **float &#124; string**  | y-position of the transformation origin |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform-origin">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform-origin</a> 

[[go to top]](#svg)

---
### setValue
Sets the element value.


```php
public SVGElement::setValue(string $strValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strValue` | **string**  |  |


[[go to top]](#svg)

---
### setViewbox
Sets the viewbox for the image.


```php
public SVGAttributesTrait::setViewbox(float $xMin, float $yMin, float $width, float $height) : void

```
The viewBox defines the position and dimension, in user space.
`xMin` and `yMin` represent the top left coordinates of the viewport. `width`
and `height` represent its dimensions.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `xMin` | **float**  |  |
| `yMin` | **float**  |  |
| `width` | **float**  |  |
| `height` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/viewBox">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/viewBox</a> 

[[go to top]](#svg)

---
### skewX
Skews the element along the x axis by a degree.


```php
public SVGAttributesTrait::skewX(float $degree) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `degree` | **float**  |  |


[[go to top]](#svg)

---
### skewY
Skews the element along the y axis by a degree.


```php
public SVGAttributesTrait::skewY(float $degree) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `degree` | **float**  |  |


[[go to top]](#svg)

---
### translate
Moves the object by x and y.


```php
public SVGAttributesTrait::translate(float $x, float $y = null) : void

```
If `y` is not provided, it is set to be equal to `x`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#translate">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#translate</a> 

[[go to top]](#svg)

---
### use
Inserts a child element by using (duplicating) the referenced element.


```php
public SVGElement::use(string|\SKien\SVGCreator\SVGElement $id, float|int $x, float|int $y, string $strStyleOrClass = null) : \SKien\SVGCreator\SVGElement

```
The referenced element can be either a symbol that is defined within the document
or any other shape that can be referenced by its id.
Any property of the referenced element can be changed.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\SVGElement**  |  |
| `x` | **float &#124; int**  |  |
| `y` | **float &#124; int**  |  |
| `strStyleOrClass` | **string**  |  |

**Return Type:** *\SKien\SVGCreator\SVGElement*



[[go to top]](#svg)

---

