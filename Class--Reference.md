# SVGCreator


### Namespace: \SKien\SVGCreator

#### Classes

| Class | Description |
|---    |---          |
| [SVG](./Class-SVG) | Class to maintain the root element of a SVG image.|
| [SVGCData](./Class-SVGCData) | Class to create CData elements inside of the SVG image.|
| [SVGComment](./Class-SVGComment) | Class to insert a comment to the SVG image.|
| [SVGElement](./Class-SVGElement) | Base class for all SVG elements.|
| [SVGGroup](./Class-SVGGroup) | Class to group other elements.|
| [SVGImage](./Class-SVGImage) | Element that includes other images inside the SVG document.|
| [SVGSymbol](./Class-SVGSymbol) | Class to define symbols in a svg image.|


#### Traits

| Trait | Description |
|---    |---          |
| [SVGAttributesTrait](./Trait-SVGAttributesTrait) | Trait for the maintenance of the SVG core attributes and transformations.|




### Namespace: \SKien\SVGCreator\ExtShapes

#### Classes

| Class | Description |
|---    |---          |
| [SVGBlockArrow](./Class-SVGBlockArrow) | This class creates SVGPath displaying blockarrows of several types.|
| [SVGBlockArrowDef](./Class-SVGBlockArrowDef) | This class describes the dimensions of an arrow- and head/pike created using the<br />`SVGBlockArrow` class.|
| [SVGStar](./Class-SVGStar) | Creates a group that contains a regular star.|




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
| [SVGCompositeEffect](./Class-SVGCompositeEffect) | This effect performs the combination of two input images pixel-wise.|
| [SVGDiffuseLightingEffect](./Class-SVGDiffuseLightingEffect) | This effect lights an image using the alpha channel as a bump map.|
| [SVGDropShadowEffect](./Class-SVGDropShadowEffect) | Effect creating a drop shadow of the input image.|
| [SVGEffect](./Class-SVGEffect) | Baseclass for any filter effects.|
| [SVGFloodEffect](./Class-SVGFloodEffect) | This filter fills the filter subregion with the given color and opacity.|
| [SVGGaussianBlurEffect](./Class-SVGGaussianBlurEffect) | This filter blurs the input image.|
| [SVGLightingEffect](./Class-SVGLightingEffect) | Base class for ligting effects.|
| [SVGMergeEffect](./Class-SVGMergeEffect) | This element allows filter effects to be applied concurrently instead of sequentially.|
| [SVGOffsetEffect](./Class-SVGOffsetEffect) | This effect allows to offset the input image.|
| [SVGSpecularLightingEffect](./Class-SVGSpecularLightingEffect) | This effect lights an image using the alpha channel as a bump map.|
| [SVGTurbulenceEffect](./Class-SVGTurbulenceEffect) | This effect creates an image using the Perlin turbulence function.|




### Namespace: \SKien\SVGCreator\Gradients

#### Classes

| Class | Description |
|---    |---          |
| [SVGGradient](./Class-SVGGradient) | Baseclass for linear and radial gradients.|
| [SVGGradientStop](./Class-SVGGradientStop) | Stop element for a gradient definition.|
| [SVGLinearGradient](./Class-SVGLinearGradient) | Creates a linear gradient.|
| [SVGRadialGradient](./Class-SVGRadialGradient) | Creates a radial gradient.|
| [SVGSimpleGradient](./Class-SVGSimpleGradient) | Creates a simple gradient from colorFrom to colorTo.|




### Namespace: \SKien\SVGCreator\Helper

#### Classes

| Class | Description |
|---    |---          |
| [Attrib](./Class-Attrib) | Class to maintain a list of attributes.|
| [Style](./Class-Style) | Class to maintain a list of styles.|




### Namespace: \SKien\SVGCreator\Marker

#### Classes

| Class | Description |
|---    |---          |
| [SVGArrowMarker](./Class-SVGArrowMarker) | Class to create some standard arrow markers.|
| [SVGBasicMarker](./Class-SVGBasicMarker) | Class to create some popular basic markers.|
| [SVGMarker](./Class-SVGMarker) | Class to define markers in a svg image.|




### Namespace: \SKien\SVGCreator\Shapes

#### Classes

| Class | Description |
|---    |---          |
| [SVGCircle](./Class-SVGCircle) | Element to draw a circle.|
| [SVGEllipse](./Class-SVGEllipse) | Element to draw a ellipse.|
| [SVGLine](./Class-SVGLine) | Element to draw a line.|
| [SVGPath](./Class-SVGPath) | Creates a path for drawing or to use for rendering text along.|
| [SVGPolygon](./Class-SVGPolygon) | Element that creates a closed shape consisting of a set of connected straight<br />lines.|
| [SVGPolyline](./Class-SVGPolyline) | Element that creates straight lines connecting several points.|
| [SVGRect](./Class-SVGRect) | Element to draw a rect.|
| [SVGShape](./Class-SVGShape) | Base class for all shapes.|


#### Traits

| Trait | Description |
|---    |---          |
| [SVGPolyTrait](./Trait-SVGPolyTrait) | Helper trait for poly elements.|




### Namespace: \SKien\SVGCreator\Text

#### Classes

| Class | Description |
|---    |---          |
| [SVGFont](./Class-SVGFont) | Loads a SVG definition from a font file.|
| [SVGText](./Class-SVGText) | Element that draws text.|
| [SVGTextPath](./Class-SVGTextPath) | Element that renders text along the shape of a `path`.|




