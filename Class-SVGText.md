<a name="svgtext"></a>
Full name:     **\SKien\SVGCreator\Text\SVGText**    
Parent class:    **[\SKien\SVGCreator\SVGElement](./Class-SVGElement)**  

---

### Element that draws text.

It's possible to apply a gradient, pattern, clipping
path, mask, or filter to a text element, like any other SVG graphics element.

The alignment of the text relative to the given position can be set with the
`setTextAlign()`and `setVAlign()` methods.

The adjustment of the text glyphs can be controled by setting the text length
and the glyph adjustment.


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/textPath">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/textPath</a> 
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Texts#textpath">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Texts#textpath</a> 
- <a target="_blank" href="https://www.w3schools.com/graphics/svg_textpath.asp">https://www.w3schools.com/graphics/svg_textpath.asp</a> 



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="style_align_start">`STYLE_ALIGN_START`|valid values to add text align to style (!! not to use with setTextAlign!!)|
|<a name="style_align_middle">`STYLE_ALIGN_MIDDLE`||
|<a name="style_align_end">`STYLE_ALIGN_END`||
|<a name="style_valign_auto">`STYLE_VALIGN_AUTO`|valid values to add text vertical align to style (!! not to use with setVAlign!!)|
|<a name="style_valign_middle">`STYLE_VALIGN_MIDDLE`||
|<a name="style_valign_hanging">`STYLE_VALIGN_HANGING`||
|<a name="render_auto">`RENDER_AUTO`|valid values for the `setTextRendering()` method|
|<a name="render_optimize_speed">`RENDER_OPTIMIZE_SPEED`||
|<a name="render_optimize_legibility">`RENDER_OPTIMIZE_LEGIBILITY`||
|<a name="render_geometric_precision">`RENDER_GEOMETRIC_PRECISION`||



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Element that draws text.|
| [setFontSize](#setfontsize) |Sets the font size.|
| [setFontWeight](#setfontweight) |Sets the font weight.|
| [setLengthAdjust](#setlengthadjust) |Sets, how the text should be compressed or stretched to fit the width defined by the textLength attribute.|
| [setRotation](#setrotation) |Sets the rotation (in degrees) applied to each letter of the text.|
| [setTextAlign](#settextalign) |Sets the vertical alignment of the text.|
| [setTextLength](#settextlength) |Sets the width that the text must fit in.|
| [setTextRendering](#settextrendering) |Sets hints to the renderer about what tradeoffs to make when rendering text.|
| [setVAlign](#setvalign) |Sets the vertical alignment of the text.|
| [shift](#shift) |Shifts the text position relative from a previous text element.|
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
Element that draws text.


```php
public SVGText::__construct(float|string $x, float|string $y, string $strText, string $strStyleOrClass = null)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float &#124; string**  |  |
| `y` | **float &#124; string**  |  |
| `strText` | **string**  |  |
| `strStyleOrClass` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/text">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/text</a> 

[[go to top]](#svgtext)

---
### setFontSize
Sets the font size.


```php
public SVGText::setFontSize(string|float $size) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `size` | **string &#124; float**  |  |


[[go to top]](#svgtext)

---
### setFontWeight
Sets the font weight.


```php
public SVGText::setFontWeight(string|float $weight) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `weight` | **string &#124; float**  |  |


[[go to top]](#svgtext)

---
### setLengthAdjust
Sets, how the text should be compressed or stretched to fit the width defined
by the textLength attribute.


```php
public SVGText::setLengthAdjust(string $strAdjust) : void

```
Valid values are
- SVG::LENGTH_ADJUST_SPACING (default)
- SVG::LENGTH_ADJUST_SPACING_AND_GLYPHS

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAdjust` | **string**  |  |


**See Also:**
- [\SKien\SVGCreator\Text\SVGText::setTextLength()](Class-SVGText#settextlength)
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/textLength">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/textLength</a> 
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/lengthAdjust">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/lengthAdjust</a> 

[[go to top]](#svgtext)

---
### setRotation
Sets the rotation (in degrees) applied to each letter of the text.


```php
public SVGText::setRotation(float|string $rotate) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `rotate` | **float &#124; string**  |  |


[[go to top]](#svgtext)

---
### setTextAlign
Sets the vertical alignment of the text.


```php
public SVGText::setTextAlign(string $strAlign) : void

```
Valid values are
- SVG::ALIGN_START (default)
- SVG::ALIGN_MIDDLE
- SVG::ALIGN_END

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAlign` | **string**  |  |


[[go to top]](#svgtext)

---
### setTextLength
Sets the width that the text must fit in.


```php
public SVGText::setTextLength(float|string $length) : void

```
The text is compressed or stretched to fit in the defined width.
By default, only the spacing between characters is adjusted, but the
glyph size can also be adjusted by setting lengthAdjust to
`SVG::LENGTH_ADJUST_SPACING_AND_GLYPHS`.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `length` | **float &#124; string**  |  |


**See Also:**
- [\SKien\SVGCreator\Text\SVGText::setLengthAdjust()](Class-SVGText#setlengthadjust)

[[go to top]](#svgtext)

---
### setTextRendering
Sets hints to the renderer about what tradeoffs to make when rendering text.


```php
public SVGText::setTextRendering(string $strTextRendering) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTextRendering` | **string**  | one of the self::RENDER_xxx consts |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/text-rendering">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/text-rendering</a> 

[[go to top]](#svgtext)

---
### setVAlign
Sets the vertical alignment of the text.


```php
public SVGText::setVAlign(string $strVAlign) : void

```
Valid values are
- SVG::VALIGN_AUTO (default)
- SVG::VALIGN_MIDDLE
- SVG::VALIGN_HANGING

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strVAlign` | **string**  |  |


[[go to top]](#svgtext)

---
### shift
Shifts the text position relative from a previous text element.


```php
public SVGText::shift(float|string $cx = null, float|string $cy = null) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `cx` | **float &#124; string**  |  |
| `cy` | **float &#124; string**  |  |


[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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



[[go to top]](#svgtext)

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



[[go to top]](#svgtext)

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



[[go to top]](#svgtext)

---
### getID
Returns the 'id' attribute.


```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svgtext)

---
### getName
Returns the current element name.


```php
public SVGElement::getName() : string

```



**Return Type:** *string*



[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

---
### getValue
Returns the current element value.


```php
public SVGElement::getValue() : string

```



**Return Type:** *string*



[[go to top]](#svgtext)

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



[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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


[[go to top]](#svgtext)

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

[[go to top]](#svgtext)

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



[[go to top]](#svgtext)

---

