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
| `textureOffsetX` | [ValueChannel](ValueChannel) | The sprite's texture offset |
| `textureOffsetY` | [ValueChannel](ValueChannel) | The sprite's texture offset |
| `textureScaleX` | [ValueChannel](ValueChannel) | The sprite's texture scaling |
| `textureScaleY` | [ValueChannel](ValueChannel) | The sprite's texture scaling |
| `layer` | [StringChannel](StringChannel) | The sprite's sorting layer name |
| `sort` | [ValueChannel](ValueChannel) | The sprite's sorting order within a layer |

**Remarks**

`textureOffsetX, textureOffsetY, textureScaleX, textureScaleY` properties are shared among all objects using the same material instance. Use `isNewMaterialInstance = true` when creating them to avoid this.

## Methods
---
### copy(isNewMaterialInstance = false)

**Description**

Create a copy of this controller, along with all of its chilren.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `isNewMaterialInstance` | bool | Whether or not to create a new material instance |

**Return types**

[SpriteController](SpriteController)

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