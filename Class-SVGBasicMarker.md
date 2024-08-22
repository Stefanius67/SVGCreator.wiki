<a name="svgbasicmarker"></a>
Full name:     **\SKien\SVGCreator\Marker\SVGBasicMarker**    
Parent class:    **[\SKien\SVGCreator\Marker\SVGMarker](./Class-SVGMarker)**  

---

### Class to create some popular basic markers.

By default, a basic markers is draw in a size of 10 x 10 (relative to the
stroke-width of the line it is attached to).
The size can be changed by setting the `$size` param of the constructor.
The fill- and stroke color can be bedined in the constructor. Deafult value is
no stroke and the strikecolor of the line is used as fillcolor for the marker.

Supported shapes:
- DOT
- SQUARE
- BAR
- TRIANGLE
- RHOMBUS

![svgbasicmarker](./images/SVGBasicMarker.png) 





## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="dot">`DOT`|A simple dot|
|<a name="square">`SQUARE`|A square|
|<a name="bar">`BAR`|A horizontal bar (90 degree to the line)|
|<a name="triangle">`TRIANGLE`|A triangle|
|<a name="rhombus">`RHOMBUS`|A rhombus (square rotated by 45 degree)|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates an basic marker of the requested shape.|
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
| [setMarkerUnits](#setmarkerunits) |Defines the coordinate system for the marker.|
| [setOrientation](#setorientation) |Defines the orientation of the marker relative to the shape it is attached to.|
| [setPos](#setpos) |Sets the size of the element.|
| [setPreserveAspectRatio](#setpreserveaspectratio) |Sets the way, how the element is scaled.|
| [setRefPoint](#setrefpoint) |Sets the refenrence point of the marker.|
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
Creates an basic marker of the requested shape.


```php
public SVGBasicMarker::__construct(int $iType = self::DOT, float|string|(float|string)[] $size = 10, string $fillColor = 'context-stroke', string $strokeColor = 'none')
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iType` | **int**  |  |
| `size` | **float &#124; string &#124; (float &#124; string)[]**  | float&#124;string: width=height=size; array: width=size[0], height=size[1] |
| `fillColor` | **string**  |  |
| `strokeColor` | **string**  |  |


**See Also:**
- [\SKien\SVGCreator\Marker\SVGBasicMarker](Class-SVGBasicMarker)

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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



[[go to top]](#svgbasicmarker)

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



[[go to top]](#svgbasicmarker)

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



[[go to top]](#svgbasicmarker)

---
### getID
Returns the 'id' attribute.


```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svgbasicmarker)

---
### getName
Returns the current element name.


```php
public SVGElement::getName() : string

```



**Return Type:** *string*



[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

---
### getValue
Returns the current element value.


```php
public SVGElement::getValue() : string

```



**Return Type:** *string*



[[go to top]](#svgbasicmarker)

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



[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

---
### setMarkerUnits
Defines the coordinate system for the marker.


```php
public SVGMarker::setMarkerUnits(string $strUnits) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUnits` | **string**  | `userSpaceOnUse` &#124; `strokeWidth` (default) |


[[go to top]](#svgbasicmarker)

---
### setOrientation
Defines the orientation of the marker relative to the shape it is attached to.


```php
public SVGMarker::setOrientation(float|string $orientation) : void

```
The value can be `auto`, `auto-start-reverse` or an angle.
> An angle is a numeric value optional succeeded by the unit type ('deg': degrees,
> 'grad': grads,  'rad': radians). If no unit is specified the value is
> interpreted in degrees.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `orientation` | **float &#124; string**  | `auto` &#124; `auto-start-reverse` &#124; [angle] (default: 0) |


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

---
### setRefPoint
Sets the refenrence point of the marker.


```php
public SVGMarker::setRefPoint(float|string $refX, float|string $refY = null) : void

```
If the `refY` value is ommited, it is set to the `refX` value.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `refX` | **float &#124; string**  | `left` &#124; `center` &#124; `right` &#124; [coordinate] (default: 0) |
| `refY` | **float &#124; string**  | `top` &#124; `center` &#124; `bottom` &#124; [coordinate] (default: 0) |


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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


[[go to top]](#svgbasicmarker)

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

[[go to top]](#svgbasicmarker)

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



[[go to top]](#svgbasicmarker)

---

