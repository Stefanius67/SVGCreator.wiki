<a name="svgblockarrow"></a>
Full name:     **\SKien\SVGCreator\ExtShapes\SVGBlockArrow**    
Parent class:    **[\SKien\SVGCreator\Shapes\SVGPath](./Class-SVGPath)**  

---

### This class creates SVGPath displaying blockarrows of several types.

In contrast to many graphics programs, where the width and length of the
arrowhead changes with the size and/or length of the arrow to be displayed, in
this implementation the dimensions of the arrowhead are explicitly defined.
The definition can be used for multiple arrows to ensure a uniform representation,
e.g. in diagrams.

![svgblockarrow](./images/SVGBlockArrow.png) 





## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="single">`SINGLE`|Draws a block arrow with a single pike at the endpoint (x2,y2)|
|<a name="double">`DOUBLE`|Draws a block arrow with a pike at start and endpoint|
|<a name="angled_vert">`ANGLED_VERT`|Draws a right-angled block arrow with a pike at the vertical endpoint (x2,y2)|
|<a name="angled_horz">`ANGLED_HORZ`|Draws a right-angled block arrow with a pike at the horizontal endpoint (x2,y2)|
|<a name="angled_double">`ANGLED_DOUBLE`|Draws a right-angled block arrow with a pike at start and endpoint|
|<a name="rounded_vert">`ROUNDED_VERT`|Draws a round-angled block arrow with a pike at the vertical endpoint (x2,y2)|
|<a name="rounded_horz">`ROUNDED_HORZ`|Draws a round-angled block arrow with a pike at the horizontal endpoint (x2,y2)|
|<a name="rounded_double">`ROUNDED_DOUBLE`|Draws a round-angled block arrow with a pike at start and endpoint|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Creates a path for drawing or to use for rendering text along.|
|**Inherited methods**| |
| [add](#add) |Adds any child element to this element.|
| [addComment](#addcomment) |Adds a comment to the image.|
| [addStyle](#addstyle) |Adds the specified style property.|
| [addTransformation](#addtransformation) |Adds the requested transformation.|
| [appendToDOM](#appendtodom) |Creates a DOM element and append it to the requested parent node.|
| [arc](#arc) |Draws an arc at given distance from current position.|
| [arcAt](#arcat) |Draws an arc at given position.|
| [close](#close) |Closes the path.|
| [curve](#curve) |Draws a bézier curve by the given distance.|
| [curveTo](#curveto) |Draws a bézier curve to the new position.|
| [flipHorz](#fliphorz) |Flips the element horizontal.|
| [flipVert](#flipvert) |Flips the element vertical.|
| [fromPolar](#frompolar) |Conversion from a given point in polar coordinates into the cartesian coordinate system.|
| [fromString](#fromstring) |Creates a new SVGPath element direct from a string definition.|
| [getAttribute](#getattribute) |Gets any attribute.|
| [getChildByName](#getchildbyname) |Gets the first child element having the requested name.|
| [getID](#getid) |Returns the 'id' attribute.|
| [getName](#getname) |Returns the current element name.|
| [getStyle](#getstyle) |Gets the requested style.|
| [getValue](#getvalue) |Returns the current element value.|
| [hasAttribute](#hasattribute) |Checks, if the requested attribute exists.|
| [horzLine](#horzline) |Draws a horizontal line from the current position by the given x distance.|
| [horzLineTo](#horzlineto) |Draws a horizontal line from the current position to the new x position.|
| [line](#line) |Draws a line from the current position by the given distances.|
| [lineTo](#lineto) |Draws a line from the current position to the new position.|
| [matrix](#matrix) |Specifies a transformation in the form of a transformation matrix of six values.|
| [move](#move) |Moves the cursor by the given distances from the current position.|
| [moveTo](#moveto) |Moves the cursor to the given position.|
| [quadraticCurve](#quadraticcurve) |Draws a quadratic bézier curve by the given distance.|
| [quadraticCurveTo](#quadraticcurveto) |Draws a quadratic bézier curve to the new position.|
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
| [setMarker](#setmarker) |Sets the marker that will be drawn at the requested position(s).|
| [setMarkerEnd](#setmarkerend) |Sets the arrowhead or polymarker that will be drawn at the final vertex of the element.|
| [setMarkerMid](#setmarkermid) |Sets the marker that will be drawn at all interior vertices of the element.|
| [setMarkerStart](#setmarkerstart) |Sets the marker that will be drawn at the first vertex of the element.|
| [setPathLength](#setpathlength) |Specifys a total length for the path.|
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
| [smoothCurve](#smoothcurve) |Draws a smooth bézier curve by the given distance.|
| [smoothCurveTo](#smoothcurveto) |Draws a smooth bézier curve to the new position.|
| [smoothQuadraticCurve](#smoothquadraticcurve) |Draws a smooth quadratic bézier curve by the given distance.|
| [smoothQuadraticCurveTo](#smoothquadraticcurveto) |Draws a smooth quadratic bézier curve to the new position.|
| [translate](#translate) |Moves the object by x and y.|
| [use](#use) |Inserts a child element by using (duplicating) the referenced element.|
| [vertLine](#vertline) |Draws a vertical line from the current position by the given y distance.|
| [vertLineTo](#vertlineto) |Draws a vertical line from the current position to the new y position.|

## Methods

### __construct
Creates a path for drawing or to use for rendering text along.


```php
public SVGBlockArrow::__construct(float $x1, float $y1, float $x2, float $y2, \SKien\SVGCreator\ExtShapes\SVGBlockArrowDef $oDef, int $iType = self::SINGLE)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x1` | **float**  |  |
| `y1` | **float**  |  |
| `x2` | **float**  |  |
| `y2` | **float**  |  |
| `oDef` | **\SKien\SVGCreator\ExtShapes\SVGBlockArrowDef**  |  |
| `iType` | **int**  |  |


[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

---
### arc
Draws an arc at given distance from current position.


```php
public SVGPath::arc(float $rx, float $ry, float $xAxisRotation, bool|int $largeArc, bool|int $sweep, float $dx, float $dy) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `rx` | **float**  |  |
| `ry` | **float**  |  |
| `xAxisRotation` | **float**  |  |
| `largeArc` | **bool &#124; int**  |  |
| `sweep` | **bool &#124; int**  |  |
| `dx` | **float**  |  |
| `dy` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#arcs">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#arcs</a> 

[[go to top]](#svgblockarrow)

---
### arcAt
Draws an arc at given position.


```php
public SVGPath::arcAt(float $rx, float $ry, float $xAxisRotation, bool|int $largeArc, bool|int $sweep, float $x, float $y) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `rx` | **float**  |  |
| `ry` | **float**  |  |
| `xAxisRotation` | **float**  |  |
| `largeArc` | **bool &#124; int**  |  |
| `sweep` | **bool &#124; int**  |  |
| `x` | **float**  |  |
| `y` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#arcs">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#arcs</a> 

[[go to top]](#svgblockarrow)

---
### close
Closes the path.


```php
public SVGPath::close() : void

```
Draws a straight line from the current position back to the first point of the path.



[[go to top]](#svgblockarrow)

---
### curve
Draws a bézier curve by the given distance.


```php
public SVGPath::curve(float $dx1, float $dy1, float $dx2, float $dy2, float $dx, float $dy) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dx1` | **float**  |  |
| `dy1` | **float**  |  |
| `dx2` | **float**  |  |
| `dy2` | **float**  |  |
| `dx` | **float**  |  |
| `dy` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

---
### curveTo
Draws a bézier curve to the new position.


```php
public SVGPath::curveTo(float $x1, float $y1, float $x2, float $y2, float $x, float $y) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x1` | **float**  |  |
| `y1` | **float**  |  |
| `x2` | **float**  |  |
| `y2` | **float**  |  |
| `x` | **float**  |  |
| `y` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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



[[go to top]](#svgblockarrow)

---
### fromString
Creates a new SVGPath element direct from a string definition.


```php
public static SVGPath::fromString(string $strPath) : \SKien\SVGCreator\Shapes\SVGPath

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string**  |  |

**Return Type:** *\SKien\SVGCreator\Shapes\SVGPath*



[[go to top]](#svgblockarrow)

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



[[go to top]](#svgblockarrow)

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



[[go to top]](#svgblockarrow)

---
### getID
Returns the 'id' attribute.


```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svgblockarrow)

---
### getName
Returns the current element name.


```php
public SVGElement::getName() : string

```



**Return Type:** *string*



[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

---
### getValue
Returns the current element value.


```php
public SVGElement::getValue() : string

```



**Return Type:** *string*



[[go to top]](#svgblockarrow)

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



[[go to top]](#svgblockarrow)

---
### horzLine
Draws a horizontal line from the current position by the given x distance.


```php
public SVGPath::horzLine(float $dx) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dx` | **float**  |  |


[[go to top]](#svgblockarrow)

---
### horzLineTo
Draws a horizontal line from the current position to the new x position.


```php
public SVGPath::horzLineTo(float $x) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |


[[go to top]](#svgblockarrow)

---
### line
Draws a line from the current position by the given distances.


```php
public SVGPath::line(float $dx, float $dy) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dx` | **float**  |  |
| `dy` | **float**  |  |


[[go to top]](#svgblockarrow)

---
### lineTo
Draws a line from the current position to the new position.


```php
public SVGPath::lineTo(float $x, float $y) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |


[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

---
### move
Moves the cursor by the given distances from the current position.


```php
public SVGPath::move(float $dx, float $dy) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dx` | **float**  |  |
| `dy` | **float**  |  |


[[go to top]](#svgblockarrow)

---
### moveTo
Moves the cursor to the given position.


```php
public SVGPath::moveTo(float $x, float $y) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |


[[go to top]](#svgblockarrow)

---
### quadraticCurve
Draws a quadratic bézier curve by the given distance.


```php
public SVGPath::quadraticCurve(float $dx1, float $dy1, float $dx, float $dy) : void

```
The quadratic curve is actually a simpler curve than the cubic one. It requires one
control point which determines the slope of the curve at both the start point and
the end point.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dx1` | **float**  |  |
| `dy1` | **float**  |  |
| `dx` | **float**  |  |
| `dy` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

---
### quadraticCurveTo
Draws a quadratic bézier curve to the new position.


```php
public SVGPath::quadraticCurveTo(float $x1, float $y1, float $x, float $y) : void

```
The quadratic curve is actually a simpler curve than the cubic one. It requires one
control point which determines the slope of the curve at both the start point and
the end point.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x1` | **float**  |  |
| `y1` | **float**  |  |
| `x` | **float**  |  |
| `y` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

---
### setMarker
Sets the marker that will be drawn at the requested position(s).


```php
public SVGShape::setMarker(string|\SKien\SVGCreator\Marker\SVGMarker $id, int $iPos) : void

```
The `$iPos` attribute can be one or a combination (binary OR) of:
- SVGMarker::MARKER_START:   at the first vertex of the element.
- SVGMarker::MARKER_MID:     at all interior vertices of the element.
- SVGMarker::MARKER_END:     at the final vertex of the element.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Marker\SVGMarker**  | marker or id of the marker. |
| `iPos` | **int**  | position(s) to draw the marker. |


[[go to top]](#svgblockarrow)

---
### setMarkerEnd
Sets the arrowhead or polymarker that will be drawn at the final vertex of the element.


```php
public SVGShape::setMarkerEnd(string|\SKien\SVGCreator\Marker\SVGMarker $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Marker\SVGMarker**  | marker or id of the marker. |


[[go to top]](#svgblockarrow)

---
### setMarkerMid
Sets the marker that will be drawn at all interior vertices of the element.


```php
public SVGShape::setMarkerMid(string|\SKien\SVGCreator\Marker\SVGMarker $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Marker\SVGMarker**  | marker or id of the marker. |


[[go to top]](#svgblockarrow)

---
### setMarkerStart
Sets the marker that will be drawn at the first vertex of the element.


```php
public SVGShape::setMarkerStart(string|\SKien\SVGCreator\Marker\SVGMarker $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Marker\SVGMarker**  | marker or id of the marker. |


[[go to top]](#svgblockarrow)

---
### setPathLength
Specifys a total length for the path.


```php
public SVGShape::setPathLength(float|string $length) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `length` | **float &#124; string**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/pathLength">https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/pathLength</a> 

[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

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


[[go to top]](#svgblockarrow)

---
### smoothCurve
Draws a smooth bézier curve by the given distance.


```php
public SVGPath::smoothCurve(float $dx2, float $dy2, float $dx, float $dy) : void

```
'Smooth' curve means that several bézier curves can be strung together to create extended,
smooth shapes. The control point on the start side will be a reflection of the control point
used on the end side of the previous bézier curve. <br>
This command can only be used, if the previous command was already a full or smooth bézier curve.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dx2` | **float**  |  |
| `dy2` | **float**  |  |
| `dx` | **float**  |  |
| `dy` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

---
### smoothCurveTo
Draws a smooth bézier curve to the new position.


```php
public SVGPath::smoothCurveTo(float $x2, float $y2, float $x, float $y) : void

```
'Smooth' curve means that several bézier curves can be strung together to create extended,
smooth shapes. The control point on the start side will be a reflection of the control point
used on the end side of the previous bézier curve. <br>
This command can only be used, if the previous command was already a full or smooth bézier curve.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x2` | **float**  |  |
| `y2` | **float**  |  |
| `x` | **float**  |  |
| `y` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

---
### smoothQuadraticCurve
Draws a smooth quadratic bézier curve by the given distance.


```php
public SVGPath::smoothQuadraticCurve(float $dx, float $dy) : void

```
'Smooth' curve means that several bézier curves can be strung together to create extended,
smooth shapes. The control point on the start side will be a reflection of the control point
used on the end side of the previous bézier curve. <br>
This command can only be used, if the previous command was already a full or smooth quadratic
bézier curve.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dx` | **float**  |  |
| `dy` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

---
### smoothQuadraticCurveTo
Draws a smooth quadratic bézier curve to the new position.


```php
public SVGPath::smoothQuadraticCurveTo(float $x, float $y) : void

```
'Smooth' curve means that several bézier curves can be strung together to create extended,
smooth shapes. The control point on the start side will be a reflection of the control point
used on the end side of the previous bézier curve. <br>
This command can only be used, if the previous command was already a full or smooth quadratic
bézier curve.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands">https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands</a> 

[[go to top]](#svgblockarrow)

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

[[go to top]](#svgblockarrow)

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



[[go to top]](#svgblockarrow)

---
### vertLine
Draws a vertical line from the current position by the given y distance.


```php
public SVGPath::vertLine(float $dy) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dy` | **float**  |  |


[[go to top]](#svgblockarrow)

---
### vertLineTo
Draws a vertical line from the current position to the new y position.


```php
public SVGPath::vertLineTo(float $y) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `y` | **float**  |  |


[[go to top]](#svgblockarrow)

---

