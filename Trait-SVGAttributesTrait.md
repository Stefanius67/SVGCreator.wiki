<a name="svgattributestrait"></a>
Full name:     **\SKien\SVGCreator\SVGAttributesTrait**    

---

### Trait for the maintenance of the SVG core attributes and transformations.

### Supported transformations:
- translate()
- scale()
- flipHorz()  => scale(-1, 1)
- flipVert()  => scale(1, -1)
- rotate()
- skewX()
- skewY()
- matrix()






## Overview
| Method | Description |
|:---  |:---         |
| [addTransformation](#addtransformation) |Adds the requested transformation.|
| [flipHorz](#fliphorz) |Flips the elemnt horizontal.|
| [flipVert](#flipvert) |Flips the elemnt vertical.|
| [getAttribute](#getattribute) |Gets any attribute.|
| [getID](#getid) ||
| [hasAttribute](#hasattribute) |Gets any attribute.|
| [matrix](#matrix) |Specifies a transformation in the form of a transformation matrix of six values.|
| [rotate](#rotate) |Rotates the element by degrees.|
| [scale](#scale) |Scales then object by x and y.|
| [setAttribute](#setattribute) |Sets any attribute.|
| [setClass](#setclass) ||
| [setDashArray](#setdasharray) ||
| [setFillColor](#setfillcolor) ||
| [setFilter](#setfilter) ||
| [setGradient](#setgradient) ||
| [setID](#setid) ||
| [setLanguage](#setlanguage) |Sets the language(s), this element is intended for.|
| [setStrokeColor](#setstrokecolor) ||
| [setStrokeWidth](#setstrokewidth) ||
| [setTransformOrigin](#settransformorigin) |Sets the origin for an item's transformations.|
| [skewX](#skewx) |Skews the element along the x axis by a degree.|
| [skewY](#skewy) |Skews the element along the y axis by a degree.|
| [translate](#translate) |Moves the object by y and y.|

## Methods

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


[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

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



[[go to top]](#svgattributestrait)

---
### getID



```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svgattributestrait)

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



[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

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


[[go to top]](#svgattributestrait)

---
### setClass



```php
public SVGAttributesTrait::setClass(string $strClass) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string**  |  |


[[go to top]](#svgattributestrait)

---
### setDashArray



```php
public SVGAttributesTrait::setDashArray(string|array $dashArray) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dashArray` | **string &#124; array**  |  |


[[go to top]](#svgattributestrait)

---
### setFillColor



```php
public SVGAttributesTrait::setFillColor(string $strFillColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFillColor` | **string**  |  |


[[go to top]](#svgattributestrait)

---
### setFilter



```php
public SVGAttributesTrait::setFilter(string|\SKien\SVGCreator\Filter\SVGFilter $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Filter\SVGFilter**  |  |


[[go to top]](#svgattributestrait)

---
### setGradient



```php
public SVGAttributesTrait::setGradient(string|\SKien\SVGCreator\Gradients\SVGGradient $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Gradients\SVGGradient**  |  |


[[go to top]](#svgattributestrait)

---
### setID



```php
public SVGAttributesTrait::setID(string $strID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string**  |  |


[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

---
### setStrokeColor



```php
public SVGAttributesTrait::setStrokeColor(string $strStrokeColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStrokeColor` | **string**  |  |


[[go to top]](#svgattributestrait)

---
### setStrokeWidth



```php
public SVGAttributesTrait::setStrokeWidth(float $fltStrokeWidth) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltStrokeWidth` | **float**  |  |


[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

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


[[go to top]](#svgattributestrait)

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


[[go to top]](#svgattributestrait)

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

[[go to top]](#svgattributestrait)

---

