<a name="svgtextpath"></a>
Full name:     **\SKien\SVGCreator\Text\SVGTextPath**    
Parent class:    **[\SKien\SVGCreator\SVGElement](./Class-SVGElement)**  

---

### Element to render text along the shape of a `path`.




**See Also:**
- [\SKien\SVGCreator\Text\SVGTextPath::__construct](Class-SVGTextPath#__construct)
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Basic_Shapes#textpath">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Basic_Shapes#textpath</a> 
- <a target="_blank" href="https://www.w3schools.com/graphics/svg_textpath.asp">https://www.w3schools.com/graphics/svg_textpath.asp</a> 





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Element to render text along the shape of a `path`.|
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
| [setGlyphSpacing](#setglyphspacing) |Sets how space between glyphs should be handled.|
| [setGradient](#setgradient) ||
| [setID](#setid) ||
| [setLanguage](#setlanguage) |Sets the language(s), this element is intended for.|
| [setLengthAdjust](#setlengthadjust) |Sets, how the text should be compressed or stretched to fit the width defined by the textLength attribute.|
| [setMethod](#setmethod) |Sets, which method to use to render individual glyphs along the path.|
| [setOffset](#setoffset) |Sets the offset from the start of zhe path.|
| [setRoot](#setroot) ||
| [setSide](#setside) |Sets which side of the path the text should be rendered.|
| [setStrokeColor](#setstrokecolor) ||
| [setStrokeWidth](#setstrokewidth) ||
| [setStyle](#setstyle) ||
| [setStyleOrClass](#setstyleorclass) |Sets either the class or style of the element.|
| [setTextLength](#settextlength) |Sets the width that the text must fit in.|
| [setTitle](#settitle) |Adds an optional title for the element.|
| [setTransformOrigin](#settransformorigin) |Sets the origin for an item's transformations.|
| [setValue](#setvalue) ||
| [skewX](#skewx) |Skews the element along the x axis by a degree.|
| [skewY](#skewy) |Skews the element along the y axis by a degree.|
| [translate](#translate) |Moves the object by y and y.|

## Methods

### __construct
Element to render text along the shape of a `path`.


```php
public SVGTextPath::__construct(string|\SKien\SVGCreator\Shapes\SVGPath $path, string $strText, float|string $offset = null, string $strStyleOrClass = null)
```
The text can be rendered along any visible path (as long as the paths
unique id is set - and known) or along a invisble path that has been
added to the `defs`

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | **string &#124; \SKien\SVGCreator\Shapes\SVGPath**  |  |
| `strText` | **string**  |  |
| `offset` | **float &#124; string**  |  |
| `strStyleOrClass` | **string**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/textPath">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/textPath</a> 

[[go to top]](#svgtextpath)

---
### setGlyphSpacing
Sets how space between glyphs should be handled.


```php
public SVGTextPath::setGlyphSpacing(string $strSpacing) : void

```
Valid values are
- SVG::GLYPH_SPACING_EXACT (default)
- SVG::GLYPH_SPACING_AUTO

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSpacing` | **string**  |  |


[[go to top]](#svgtextpath)

---
### setLengthAdjust
Sets, how the text should be compressed or stretched to fit the width defined
by the textLength attribute.


```php
public SVGTextPath::setLengthAdjust(string $strAdjust) : void

```
Valid values are
- SVG::LENGTH_ADJUST_SPACING (default)
- SVG::LENGTH_ADJUST_SPACING_AND_GLYPHS

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAdjust` | **string**  |  |


[[go to top]](#svgtextpath)

---
### setMethod
Sets, which method to use to render individual glyphs along the path.


```php
public SVGTextPath::setMethod(string $strMethod) : void

```
Valid values are
- SVG::METHOD_ALIGN (default)
- SVG::METHOD_STRETCH

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strMethod` | **string**  |  |


[[go to top]](#svgtextpath)

---
### setOffset
Sets the offset from the start of zhe path.


```php
public SVGTextPath::setOffset(float|string $offset) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `offset` | **float &#124; string**  |  |


[[go to top]](#svgtextpath)

---
### setSide
Sets which side of the path the text should be rendered.


```php
public SVGTextPath::setSide(string $side) : void

```
Valid values are
- SVG::RENDER_LEFT (default)
- SVG::RENDER_RICGHT

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `side` | **string**  |  |


[[go to top]](#svgtextpath)

---
### setTextLength
Sets the width that the text must fit in.


```php
public SVGTextPath::setTextLength(float|string $length) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `length` | **float &#124; string**  |  |


[[go to top]](#svgtextpath)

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



[[go to top]](#svgtextpath)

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


[[go to top]](#svgtextpath)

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


[[go to top]](#svgtextpath)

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


[[go to top]](#svgtextpath)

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



[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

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



[[go to top]](#svgtextpath)

---
### getID



```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svgtextpath)

---
### getName



```php
public SVGElement::getName() : string

```



**Return Type:** *string*



[[go to top]](#svgtextpath)

---
### getValue



```php
public SVGElement::getValue() : string

```



**Return Type:** *string*



[[go to top]](#svgtextpath)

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



[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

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


[[go to top]](#svgtextpath)

---
### setClass



```php
public SVGAttributesTrait::setClass(string $strClass) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string**  |  |


[[go to top]](#svgtextpath)

---
### setDashArray



```php
public SVGAttributesTrait::setDashArray(string|array $dashArray) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dashArray` | **string &#124; array**  |  |


[[go to top]](#svgtextpath)

---
### setFillColor



```php
public SVGAttributesTrait::setFillColor(string $strFillColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFillColor` | **string**  |  |


[[go to top]](#svgtextpath)

---
### setFilter



```php
public SVGAttributesTrait::setFilter(string|\SKien\SVGCreator\Filter\SVGFilter $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Filter\SVGFilter**  |  |


[[go to top]](#svgtextpath)

---
### setGradient



```php
public SVGAttributesTrait::setGradient(string|\SKien\SVGCreator\Gradients\SVGGradient $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Gradients\SVGGradient**  |  |


[[go to top]](#svgtextpath)

---
### setID



```php
public SVGAttributesTrait::setID(string $strID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string**  |  |


[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

---
### setRoot



```php
public SVGElement::setRoot(\SKien\SVGCreator\SVG $oRoot) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oRoot` | **\SKien\SVGCreator\SVG**  |  |


[[go to top]](#svgtextpath)

---
### setStrokeColor



```php
public SVGAttributesTrait::setStrokeColor(string $strStrokeColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStrokeColor` | **string**  |  |


[[go to top]](#svgtextpath)

---
### setStrokeWidth



```php
public SVGAttributesTrait::setStrokeWidth(float $fltStrokeWidth) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltStrokeWidth` | **float**  |  |


[[go to top]](#svgtextpath)

---
### setStyle



```php
public SVGElement::setStyle(string $strStyle) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyle` | **string**  |  |


[[go to top]](#svgtextpath)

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


[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

---
### setValue



```php
public SVGElement::setValue(string $strValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strValue` | **string**  |  |


[[go to top]](#svgtextpath)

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


[[go to top]](#svgtextpath)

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


[[go to top]](#svgtextpath)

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

[[go to top]](#svgtextpath)

---

