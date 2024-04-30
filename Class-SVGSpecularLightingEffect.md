<a name="svgspecularlightingeffect"></a>
Full name:     **\SKien\SVGCreator\Filter\Effects\SVGSpecularLightingEffect**    
Parent class:    **[\SKien\SVGCreator\Filter\Effects\SVGLightingEffect](./Class-SVGLightingEffect)**  

---

### This effect lights an image using the alpha channel as a bump map.

The resulting image is an RGBA image based on the light color. The
lighting calculation follows the standard specular component of the
Phong lighting model {@link https://en.wikipedia.org/wiki/Phong_reflection_model}.


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feDiffuseLighting">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feDiffuseLighting</a> 





## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |This effect lights an image using the alpha channel as a bump map.|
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
| [setDistantLight](#setdistantlight) ||
| [setFillColor](#setfillcolor) ||
| [setFilter](#setfilter) ||
| [setGradient](#setgradient) ||
| [setID](#setid) ||
| [setInput](#setinput) |Sets the input image to use.|
| [setLanguage](#setlanguage) |Sets the language(s), this element is intended for.|
| [setPointLight](#setpointlight) ||
| [setResult](#setresult) |Sets the name of the effect result.|
| [setRoot](#setroot) ||
| [setSpotLight](#setspotlight) ||
| [setStrokeColor](#setstrokecolor) ||
| [setStrokeWidth](#setstrokewidth) ||
| [setStyle](#setstyle) ||
| [setStyleOrClass](#setstyleorclass) |Sets either the class or style of the element.|
| [setTitle](#settitle) |Adds an optional title for the element.|
| [setTransformOrigin](#settransformorigin) |Sets the origin for an item's transformations.|
| [setValue](#setvalue) ||
| [skewX](#skewx) |Skews the element along the x axis by a degree.|
| [skewY](#skewy) |Skews the element along the y axis by a degree.|
| [translate](#translate) |Moves the object by y and y.|

## Methods

### __construct
This effect lights an image using the alpha channel as a bump map.


```php
public SVGSpecularLightingEffect::__construct(string $strIn, string $strLightingColor, float $surfaceScale, float $specularConstant = null, float $specularExponent = null, float $kernelUnitLength = null)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strIn` | **string**  |  |
| `strLightingColor` | **string**  |  |
| `surfaceScale` | **float**  |  |
| `specularConstant` | **float**  |  |
| `specularExponent` | **float**  |  |
| `kernelUnitLength` | **float**  |  |


**See Also:**
- [\SKien\SVGCreator\Filter\Effects\SVGSpecularLightingEffect](Class-SVGSpecularLightingEffect)
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feSpecularLighting">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feSpecularLighting</a> 

[[go to top]](#svgspecularlightingeffect)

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



[[go to top]](#svgspecularlightingeffect)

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


[[go to top]](#svgspecularlightingeffect)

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


[[go to top]](#svgspecularlightingeffect)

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


[[go to top]](#svgspecularlightingeffect)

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



[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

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



[[go to top]](#svgspecularlightingeffect)

---
### getID



```php
public SVGAttributesTrait::getID() : string

```



**Return Type:** *string*



[[go to top]](#svgspecularlightingeffect)

---
### getName



```php
public SVGElement::getName() : string

```



**Return Type:** *string*



[[go to top]](#svgspecularlightingeffect)

---
### getValue



```php
public SVGElement::getValue() : string

```



**Return Type:** *string*



[[go to top]](#svgspecularlightingeffect)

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



[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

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


[[go to top]](#svgspecularlightingeffect)

---
### setClass



```php
public SVGAttributesTrait::setClass(string $strClass) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strClass` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setDashArray



```php
public SVGAttributesTrait::setDashArray(string|array $dashArray) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dashArray` | **string &#124; array**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setDistantLight



```php
public SVGLightingEffect::setDistantLight(float $azimuth, float $elevation) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `azimuth` | **float**  |  |
| `elevation` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feDistantLight">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feDistantLight</a> 

[[go to top]](#svgspecularlightingeffect)

---
### setFillColor



```php
public SVGAttributesTrait::setFillColor(string $strFillColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFillColor` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setFilter



```php
public SVGAttributesTrait::setFilter(string|\SKien\SVGCreator\Filter\SVGFilter $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Filter\SVGFilter**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setGradient



```php
public SVGAttributesTrait::setGradient(string|\SKien\SVGCreator\Gradients\SVGGradient $id) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | **string &#124; \SKien\SVGCreator\Gradients\SVGGradient**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setID



```php
public SVGAttributesTrait::setID(string $strID) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strID` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setInput
Sets the input image to use.


```php
public SVGEffect::setInput(string $strInput) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strInput` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

---
### setPointLight



```php
public SVGLightingEffect::setPointLight(float $x, float $y, float $z) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |
| `z` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/fePointLight">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/fePointLight</a> 

[[go to top]](#svgspecularlightingeffect)

---
### setResult
Sets the name of the effect result.


```php
public SVGEffect::setResult(string $strResult) : void

```
The name of a effect is needed, if a filter contains the combination
of multiple effects and one effect needs the computed result of an
preceeding filter.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strResult` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setRoot



```php
public SVGElement::setRoot(\SKien\SVGCreator\SVG $oRoot) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oRoot` | **\SKien\SVGCreator\SVG**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setSpotLight



```php
public SVGLightingEffect::setSpotLight(float $x, float $y, float $z, float $pointsAtX = null, float $pointsAtY = null, float $pointsAtZ = null, float $specularExponent = null, float $limitingConeAngle = null) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float**  |  |
| `y` | **float**  |  |
| `z` | **float**  |  |
| `pointsAtX` | **float**  |  |
| `pointsAtY` | **float**  |  |
| `pointsAtZ` | **float**  |  |
| `specularExponent` | **float**  |  |
| `limitingConeAngle` | **float**  |  |


**See Also:**
- <a target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feSpotLight">https://developer.mozilla.org/en-US/docs/Web/SVG/Element/feSpotLight</a> 

[[go to top]](#svgspecularlightingeffect)

---
### setStrokeColor



```php
public SVGAttributesTrait::setStrokeColor(string $strStrokeColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStrokeColor` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setStrokeWidth



```php
public SVGAttributesTrait::setStrokeWidth(float $fltStrokeWidth) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltStrokeWidth` | **float**  |  |


[[go to top]](#svgspecularlightingeffect)

---
### setStyle



```php
public SVGElement::setStyle(string $strStyle) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyle` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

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


[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

---
### setValue



```php
public SVGElement::setValue(string $strValue) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strValue` | **string**  |  |


[[go to top]](#svgspecularlightingeffect)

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


[[go to top]](#svgspecularlightingeffect)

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


[[go to top]](#svgspecularlightingeffect)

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

[[go to top]](#svgspecularlightingeffect)

---

