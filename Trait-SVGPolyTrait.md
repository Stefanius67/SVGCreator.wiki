<a name="svgpolytrait"></a>
Full name:     **\SKien\SVGCreator\Shapes\SVGPolyTrait**    

---

### Helper trait for poly elements.

TODO: REVIEW

- Polyline
- Polygon






## Overview
| Method | Description |
|:---  |:---         |
| [buildPoints](#buildpoints) |Builds a list of points from an array for poly elements.|

## Methods

### buildPoints
Builds a list of points from an array for poly elements.


```php
public SVGPolyTrait::buildPoints(array $aPoints) : string

```
The array of points can be a flat (1-dimensional) list of sequential values with
alterning x and y coordinates or a list of arrays (2-dimensional) each holds a
x/y point.
<pre>
// sequential
$aFlat = [x1, y1, x2, y2, ..., xn, yn];
// points
$aPoints = [
    [x1, y1],
    [x2, y2],
    ...
    [xn, xn],
];
</pre>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `aPoints` | **array**  |  |

**Return Type:** *string*



[[go to top]](#svgpolytrait)

---

