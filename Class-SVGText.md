<a name="svgtext"></a>
Full name:     **\SKien\SVGCreator\Text\SVGText**    
Parent class:    **[\SKien\SVGCreator\SVGElement](./Class-SVGElement)**  

---

### Element that draws text. It's possible to apply a gradient, pattern, clipping
path, mask, or filter to <text>, like any other SVG graphics element.




**See Also:**
- [\SKien\SVGCreator\Text\SVGText::__construct](Class-SVGText#__construct)



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="style_align_start">`STYLE_ALIGN_START`|valid values for Text align|
|<a name="style_align_middle">`STYLE_ALIGN_MIDDLE`||
|<a name="style_align_end">`STYLE_ALIGN_END`||
|<a name="style_valign_auto">`STYLE_VALIGN_AUTO`|valid values for Text vertical align|
|<a name="style_valign_middle">`STYLE_VALIGN_MIDDLE`||
|<a name="style_valign_hanging">`STYLE_VALIGN_HANGING`||



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Element that draws text.|
| [add](#add) ||
| [addComment](#addcomment) |Adds a comment to the image.|
| [addStyle](#addstyle) ||
| [addTransformation](#addtransformation) |Adds the requested transformation.|
| [appendToDOM](#appendtodom) |Create DOM element and append it to the requested parent node.|
| [flipHorz](#fliphorz) |Flips the elemnt horizontal.|
| [flipVert](#flipvert) |Flips the elemnt vertical.|
| [getAttribute](#getattribute) |Gets any attribute.|
| [getID](#getid) ||
| [getName](#getname) ||
| [getValue](#getvalue) ||
| [hasAttribute](#hasattribute) |Gets any attribute.|
| [matrix](#matrix) |Specifies a transformation in the form of a transformation matrix of six values.|
| [rotate](#rotate) |Rotates the element by degrees.|
| [scale](#scale) |Scales then object by x and y.|
| [setAttribute](#setattribute) |Sets any attribute.|
| [setClass](#setclass) ||
| [setDashArray](#setdasharray) ||
| [setFillColor](#setfillcolor) ||
| [setFilter](#setfilter) ||
| [setFontSize](#setfontsize) |Sets the font size.|
| [setFontWeight](#setfontweight) |Sets the font weight.|
| [setGradient](#setgradient) ||
| [setID](#setid) ||
| [setLanguage](#setlanguage) |Sets the language(s), this element is intended for.|
| [setLengthAdjust](#setlengthadjust) |Sets, how the text should be compressed or stretched to fit the width defined by the textLength attribute.|
| [setRoot](#setroot) ||
| [setRotation](#setrotation) |Sets the rotation (in degrees) applied to each letter of the text.|
| [setStrokeColor](#setstrokecolor) ||
| [setStrokeWidth](#setstrokewidth) ||
| [setStyle](#setstyle) ||
| [setStyleOrClass](#setstyleorclass) |Sets either the class or style of the element.|
| [setTextAlign](#settextalign) |Sets the vertical alignment of the text.|
| [setTextLength](#settextlength) |Sets the width that the text must fit in.|
| [setTitle](#settitle) |Adds an optional title for the element.|
| [setTransformOrigin](#settransformorigin) |Sets the origin for an item's transformations.|
| [setVAlign](#setvalign) |Sets the vertical alignment of the text.|
| [setValue](#setvalue) ||
| [shift](#shift) |Shifts the text position relative from a previous text element.|
| [skewX](#skewx) |Skews the element along the x axis by a degree.|
| [skewY](#skewy) |Skews the element along the y axis by a degree.|
| [translate](#translate) |Moves the object by y and y.|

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


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `length` | **float &#124; string**  |  |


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



```php
public SVGElement::add(\SKien\SVGCreator\SVGElement $oElement) : \SKien\SVGCreator\SVGElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oElement` | **\SKien\SVGCreator\SVGElement**  |  |

**Return Type:** *\SKien\SVGCreator\SVGElement*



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
| `strComment` | **string**  |  |


[[go to top]](#svgtext)

---
### addStyle



```php
public SVGElement::addStyle(string $strName, float|string $value) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `value` | **float &#124; string**  |  |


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
Create DOM element and append it to the requested parent node.


```php
public SVGElement::appendToDOM(\DOMNode $oParent) : \DOMNode|false

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oParent` | **\DOMNode**  |  |

**Return Type:** *\DOMNode|false*



[[go to top]](#svgtext)

---
### flipHorz
Flips the elemnt horizontal.


```php
public SVGAttributesTrait::flipHorz(float|string $xOrg = null, float|string $yOrg = null) : void

```
Note that the element is also moved by the horizontal flipping it. Therefore it
is recommended  to set the X-origin of the transformation to the center of the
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
### flipVert
Flips the elemnt vertical.


```php
public SVGAttributesTrait::flipVert(float|string $xOrg = null, float|string $yOrg = null) : void

```
Note that the element is also moved by the horizontal flipping it. Therefore it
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
### getAttribute
Gets any attribute.


```php
public SVGAttributesTrait::getAttribute(string $strName) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |

**Return Type:** *string*



[[go to top]](#svgtext)

---
### getID



```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svgtext)

---
### getName



```php
public SVGElement::getName() : string

```



**Return Type:** *string*



[[go to top]](#svgtext)

---
### getValue



```php
public SVGElement::getValue() : string

```



**Return Type:** *string*



[[go to top]](#svgtext)

---
### hasAttribute
Gets any attribute.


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
public SVGAttributesTrait::matrix(array|string $matrix, float|string $xOrg = null, float|string $yOrg = null) : void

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
| `matrix` | **array &#124; string**  |  |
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
Scales then object by x and y.


```php
public SVGAttributesTrait::scale(float $x, float $y = null, float|string $xOrg = null, float|string $yOrg = null) : void

```
If y is not provided, it is set to be equal to x.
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
- [\SKien\SVGCreator\SVGAttributesTrait::setTransformOrigin()](Class-SVGAttributesTrait#settransformorigin)
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#scale</a> 

[[go to top]](#svgtext)

---
### setAttribute
Sets any attribute.


```php
public SVGAttributesTrait::setAttribute(string $strName, mixed $value, bool $bUnset = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string**  |  |
| `value` | **mixed**  |  |
| `bUnset` | **bool**  |  |


[[go to top]](#svgtext)

---
### setClass



```php
public SVGAttributesTrait::setClass(string $strClass) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string**  |  |


[[go to top]](#svgtext)

---
### setDashArray



```php
public SVGAttributesTrait::setDashArray(string|array $dashArray) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dashArray` | **string &#124; array**  |  |


[[go to top]](#svgtext)

---
### setFillColor



```php
public SVGAttributesTrait::setFillColor(string $strFillColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFillColor` | **string**  |  |


[[go to top]](#svgtext)

---
### setFilter



```php
public SVGAttributesTrait::setFilter(string|\SKien\SVGCreator\Filter\SVGFilter $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Filter\SVGFilter**  |  |


[[go to top]](#svgtext)

---
### setGradient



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
### setRoot



```php
public SVGElement::setRoot(\SKien\SVGCreator\SVG $oRoot) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oRoot` | **\SKien\SVGCreator\SVG**  |  |


[[go to top]](#svgtext)

---
### setStrokeColor



```php
public SVGAttributesTrait::setStrokeColor(string $strStrokeColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStrokeColor` | **string**  |  |


[[go to top]](#svgtext)

---
### setStrokeWidth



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



```php
public SVGElement::setStyle(string $strStyle) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyle` | **string**  |  |


[[go to top]](#svgtext)

---
### setStyleOrClass
Sets either the class or style of the element.


```php
public SVGElement::setStyleOrClass(string $strStyleOrClass) : void

```
If the parameter contains at least one ":", it is a style definition, otherwise
the value is treated as a class name.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyleOrClass` | **string**  |  |


[[go to top]](#svgtext)

---
### setTitle
Adds an optional title for the element.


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
> Exception ist the root &ltsvg&gt elements and &ltsvg&gt elements that are a direct
  child of a foreignObject whose transform-origin is 50% 50%. <br>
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



```php
public SVGElement::setValue(string $strValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strValue` | **string**  |  |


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
Moves the object by y and y.


```php
public SVGAttributesTrait::translate(float $x, float $y = null) : void

```
If y is not provided, it is set to be equal to x.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#translate">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform#translate</a> 

[[go to top]](#svgtext)

---

