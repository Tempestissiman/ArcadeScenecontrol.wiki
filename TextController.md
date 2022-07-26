**Descriptions**

Controller for a sprite object.

**Remarks**

Inherited from [Controller](Controller)

## Properties
---
| Name | Type | Description |
| - | - | - |
| `isPersistent` | bool | Whether or not this controller is persistent |
| `active` | [ValueChannel](ValueChannel) | Value 1 means object is enabled, 0 means object is disabled |
| `translationX` | [ValueChannel](ValueChannel) | The sprite's position |
| `translationY` | [ValueChannel](ValueChannel) | The sprite's position |
| `translationZ` | [ValueChannel](ValueChannel) | The sprite's position |
| `rotationX` | [ValueChannel](ValueChannel) | The sprite's rotation |
| `rotationY` | [ValueChannel](ValueChannel) | The sprite's rotation |
| `rotationZ` | [ValueChannel](ValueChannel) | The sprite's rotation |
| `scaleX` | [ValueChannel](ValueChannel) | The sprite's scaling |
| `scaleY` | [ValueChannel](ValueChannel) | The sprite's scaling |
| `scaleZ` | [ValueChannel](ValueChannel) | The sprite's scaling |
| `colorR` | [ValueChannel](ValueChannel) | The sprite's color |
| `colorG` | [ValueChannel](ValueChannel) | The sprite's color |
| `colorB` | [ValueChannel](ValueChannel) | The sprite's color |
| `colorA` | [ValueChannel](ValueChannel) | The sprite's color |
| `colorH` | [ValueChannel](ValueChannel) | Hue shift modification of the color |
| `colorS` | [ValueChannel](ValueChannel) | Saturation modification of the color |
| `colorV` | [ValueChannel](ValueChannel) | Brightness modification of the color |
| `rectW` | [ValueChannel](ValueChannel) | The image's width |
| `rectH` | [ValueChannel](ValueChannel) | The image's height |
| `anchorMinX` | [ValueChannel](ValueChannel) | The image's anchor |
| `anchorMinY` | [ValueChannel](ValueChannel) | The image's anchor |
| `anchorMaxX` | [ValueChannel](ValueChannel) | The image's anchor |
| `anchorMaxY` | [ValueChannel](ValueChannel) | The image's anchor |
| `pivotX` | [ValueChannel](ValueChannel) | The image's pivot |
| `pivotY` | [ValueChannel](ValueChannel) | The image's pivot |
| `text` | [StringChannel](StringChannel) | The text's content |
| `fontSize` | [ValueChannel](ValueChannel) | The text's font size |
| `lineSpacing` | [ValueChannel](ValueChannel) | The text's line spacing |
| `font` | [StringChannel](StringChannel) | The text's font |

**Remarks**

`anchorMinX, anchorMinY, anchorMaxX, anchorMaxY` will affect how `width` and `height` will convert into actual size of the object.

`pivotX, pivotY` will affect how `translationX` and `translationY` will convert into actual position of the object.

`font` must be a name of a font already installed on the user's operating system.

## Methods
---
### copy()

**Description**

Create a copy of this controller, along with all of its chilren.

**Parameters**

_

**Return types**

[TextController](TextController)

**Remarks**

_

---
### getChildren()

**Descriptions**

Return all controllers parented to this controller.

**Parameters**

_

**Return types**

Table of [Controller](Controller)

**Remarks**

_

---
### setParent(controller)

**Descriptions**

Set the parent to another controller.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `controller` | [Controller](Controller) | The controller to parent to |

**Return types**

nil

**Remarks**

_