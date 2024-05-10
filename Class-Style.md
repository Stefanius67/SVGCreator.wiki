<a name="style"></a>
Full name:     **\SKien\SVGCreator\Helper\Style**    
Implements:    **\Stringable**  

---

### Class to maintain a list of styles.

TODO: REVIEW






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Maintains a list of styles.|
| [__toString](#__tostring) |Converts the object to a readable string to use in CSS or other style definitions.|
| [addToDOMNode](#addtodomnode) |Adds the style definition to a DOM element.|
| [clear](#clear) |Clears the ArrayObject data.|
| [parse](#parse) |Parses the given style definitions into the internal list.|

## Methods

### __construct
Maintains a list of styles.


```php
public Style::__construct(string|array<string,string|float> $style = '')
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `style` | **string &#124; array<string,string &#124; float>**  |  |


[[go to top]](#style)

---
### __toString
Converts the object to a readable string to use in CSS or other style definitions.


```php
public Style::__toString() : string

```
An style property is represented by its name, which is assigned its value using the
':' character. Multiple attributes are separated from each other by semicolon ';'.


**Return Type:** *string*



**See Also:**
- [\Stringable::__toString()](Class-Stringable#__tostring)

[[go to top]](#style)

---
### addToDOMNode
Adds the style definition to a DOM element.


```php
public Style::addToDOMNode(\DOMElement $oNode) : \DOMElement

```
The composed style string is set as 'style' attribute.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oNode` | **\DOMElement**  |  |

**Return Type:** *\DOMElement*



[[go to top]](#style)

---
### clear
Clears the ArrayObject data.


```php
public Style::clear() : void

```




[[go to top]](#style)

---
### parse
Parses the given style definitions into the internal list.


```php
public Style::parse(string $strStyleDef) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStyleDef` | **string**  |  |


[[go to top]](#style)

---

