<a name="attrib"></a>
Full name:     **\SKien\SVGCreator\Helper\Attrib**    
Implements:    **\Stringable**  

---

### 








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Maintains a list of attributes.|
| [__toString](#__tostring) |Converts the object to a readable string to use in HTML or other attribute definitions.|
| [addToDOMNode](#addtodomnode) |Adds the attributes to a DOM element.|
| [clear](#clear) |Clears the ArrayObject data.|
| [parse](#parse) |Parses the given list of attributes into the internal list.|

## Methods

### __construct
Maintains a list of attributes.


```php
public Attrib::__construct(string|array<string,string|float> $attrib = '')
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `attrib` | **string &#124; array<string,string &#124; float>**  |  |


[[go to top]](#attrib)

---
### __toString
Converts the object to a readable string to use in HTML or other attribute definitions.


```php
public Attrib::__toString() : string

```
{@inheritDoc}


**Return Type:** *string*



**See Also:**
- [\Stringable::__toString()](Class-Stringable#__tostring)

[[go to top]](#attrib)

---
### addToDOMNode
Adds the attributes to a DOM element.


```php
public Attrib::addToDOMNode(\DOMElement $oNode) : \DOMElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oNode` | **\DOMElement**  |  |

**Return Type:** *\DOMElement*



[[go to top]](#attrib)

---
### clear
Clears the ArrayObject data.


```php
public Attrib::clear() : void

```




[[go to top]](#attrib)

---
### parse
Parses the given list of attributes into the internal list.


```php
public Attrib::parse(string $strAttributes) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strAttributes` | **string**  |  |


[[go to top]](#attrib)

---

