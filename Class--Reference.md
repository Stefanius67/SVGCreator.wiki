# SVGCreator


### Namespace: \SKien\SVGCreator

#### Classes

| Class | Description |
|---    |---          |
| [SVG](./Class-SVG) | Another package: {@link https://github.com/meyfa/php-svg/tree/main}|
| [SVGCData](./Class-SVGCData) | Class to create CData elements inside of the SVG image.|
| [SVGComment](./Class-SVGComment) | Class to insert a comment to the SVG image.|
| [SVGElement](./Class-SVGElement) | Base class for all SVG elements.|
| [SVGGroup](./Class-SVGGroup) | Class to group multiple elements.|
| [SVGImage](./Class-SVGImage) | Element that includes other images inside the SVG document. It can display<br />raster image files or other SVG files.|


#### Traits

| Trait | Description |
|---    |---          |
| [SVGAttributesTrait](./Trait-SVGAttributesTrait) | Trait for the maintenance of the SVG core attributes and transformations.|




### Namespace: \SKien\SVGCreator\Filter

#### Classes

| Class | Description |
|---    |---          |
| [SVGBlurShadowFilter](./Class-SVGBlurShadowFilter) | Filter that creates a blur drop shadow of the input image.|
| [SVGCamouflageFilter](./Class-SVGCamouflageFilter) | Filter that creates a random &#039;camouflage&#039; pattern.|
| [SVGDropShadowFilter](./Class-SVGDropShadowFilter) | Simple filter that uses the DropShaddowEffect.|
| [SVGFilter](./Class-SVGFilter) | Container element for several filter effects.|
| [SVGRoughplasterFilter](./Class-SVGRoughplasterFilter) | Filter that creates a &#039;roughplaster&#039; texture.|
| [SVGSaturationFilter](./Class-SVGSaturationFilter) | Simple filter that controls the color saturation.|
| [SVGWoodFilter](./Class-SVGWoodFilter) | Filter that creates a wood texture.|




### Namespace: \SKien\SVGCreator\Filter\Effects

#### Classes

| Class | Description |
|---    |---          |
| [SVGBlendEffect](./Class-SVGBlendEffect) | This effect composes two objects together ruled by a certain blending mode.|
| [SVGColorMatrixEffect](./Class-SVGColorMatrixEffect) | This filter changes colors based on a transformation matrix.|
| [SVGComponentTransferEffect](./Class-SVGComponentTransferEffect) | This effect performs color-component-wise remapping of data for each pixel.|
| [SVGCompositeEffect](./Class-SVGCompositeEffect) | This effect performs the combination of two input images pixel-wise using one<br />of the Porter-Duff compositing operations: &lt;br&gt;<br />- `over`<br />- `in`<br />- `atop`<br />- `out`<br />- `xor`<br />- `lighter`<br />- `arithmetic`.|
| [SVGDiffuseLightingEffect](./Class-SVGDiffuseLightingEffect) | This effect lights an image using the alpha channel as a bump map.|
| [SVGDropShadowEffect](./Class-SVGDropShadowEffect) | Baseclass for any filter effects.|
| [SVGEffect](./Class-SVGEffect) | Baseclass for any filter effects.|
| [SVGFloodEffect](./Class-SVGFloodEffect) | This filter fills the filter subregion with the given color and opacity.|
| [SVGGaussianBlurEffect](./Class-SVGGaussianBlurEffect) | This filter blurs the input image by the amount specified in stdDeviation, which<br />defines the bell-curve.|
| [SVGLightingEffect](./Class-SVGLightingEffect) | Base class for ligting effects.|
| [SVGMergeEffect](./Class-SVGMergeEffect) | This filter primitive composes two objects together ruled by a certain blending mode.|
| [SVGOffsetEffect](./Class-SVGOffsetEffect) | Baseclass for any filter effects.|
| [SVGSpecularLightingEffect](./Class-SVGSpecularLightingEffect) | This effect lights an image using the alpha channel as a bump map.|
| [SVGTurbulenceEffect](./Class-SVGTurbulenceEffect) | This filter fills the filter subregion with the given color and opacity.|




### Namespace: \SKien\SVGCreator\Gradients

#### Classes

| Class | Description |
|---    |---          |
| [SVGGradient](./Class-SVGGradient) | Base class for all SVG elements.|
| [SVGGradientStop](./Class-SVGGradientStop) | Stop elemnt for a gradient definition.|
| [SVGLinearGradient](./Class-SVGLinearGradient) | Base class for all SVG elements.|
| [SVGRadialGradient](./Class-SVGRadialGradient) | Base class for all SVG elements.|




### Namespace: \SKien\SVGCreator\Helper

#### Classes

| Class | Description |
|---    |---          |
| [Attrib](./Class-Attrib) | Class to maintain a list of attributes.|
| [Style](./Class-Style) | Class to maintain a list of styles.|




### Namespace: \SKien\SVGCreator\Shapes

#### Classes

| Class | Description |
|---    |---          |
| [SVGCircle](./Class-SVGCircle) | Element to draw a circle.|
| [SVGEllipse](./Class-SVGEllipse) | Element to draw a ellipse.|
| [SVGLine](./Class-SVGLine) | Element to draw a line.|
| [SVGPath](./Class-SVGPath) | Generic element to define a shape.|
| [SVGPolygon](./Class-SVGPolygon) | Element that creates  a closed shape consisting of a set of connected straight<br />line segments. The last point is connected to the first point.|
| [SVGPolyline](./Class-SVGPolyline) | Element that creates straight lines connecting several points.|
| [SVGRect](./Class-SVGRect) | Element to draw a rect.|
| [SVGShape](./Class-SVGShape) | Base class for all shapes:<br />- circle<br />- ellipse<br />- line<br />- path<br />- polygon<br />- polyline<br />- rect|


#### Traits

| Trait | Description |
|---    |---          |
| [SVGPolyTrait](./Trait-SVGPolyTrait) | Helper trait for poly elements<br />- Polyline<br />- Polygon|




### Namespace: \SKien\SVGCreator\Text

#### Classes

| Class | Description |
|---    |---          |
| [SVGText](./Class-SVGText) | Element that draws text. It&#039;s possible to apply a gradient, pattern, clipping<br />path, mask, or filter to &lt;text&gt;, like any other SVG graphics element.|
| [SVGTextPath](./Class-SVGTextPath) | Element that renders text along the shape of a `path`.|




