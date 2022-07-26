**Descriptions**

Controller for a canvas object.

**Remarks**

Inherited from [Controller](Controller)

A canvas does not draw anything on its own, but is used for containing other objects like images, texts, sprites, etc.

It's also how you can change the sorting layer and sorting order of images and texts, which do not have such properties on their own.

A canvas can either be world-space, or screen-space, which is determined by when it was created through `Scene.createCanvas`

## Properties
---
| Name | Type | Description |
| - | - | - |
| `isPersistent` | bool | Whether or not this controller is persistent |
| `active` | [ValueChannel](ValueChannel) | Value 1 means object is enabled, 0 means object is disabled |
| `translationX` | [ValueChannel](ValueChannel) | The image's position |
| `translationY` | [ValueChannel](ValueChannel) | The image's position |
| `translationZ` | [ValueChannel](ValueChannel) | The image's position |
| `rotationX` | [ValueChannel](ValueChannel) | The image's rotation |
| `rotationY` | [ValueChannel](ValueChannel) | The image's rotation |
| `rotationZ` | [ValueChannel](ValueChannel) | The image's rotation |
| `scaleX` | [ValueChannel](ValueChannel) | The image's scaling |
| `scaleY` | [ValueChannel](ValueChannel) | The image's scaling |
| `scaleZ` | [ValueChannel](ValueChannel) | The image's scaling |
| `colorR` | [ValueChannel](ValueChannel) | The image's color |
| `colorG` | [ValueChannel](ValueChannel) | The image's color |
| `colorB` | [ValueChannel](ValueChannel) | The image's color |
| `colorA` | [ValueChannel](ValueChannel) | The image's color |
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
| `textureOffsetX` | [ValueChannel](ValueChannel) | The image's texture offset |
| `textureOffsetY` | [ValueChannel](ValueChannel) | The image's texture offset |
| `textureScaleX` | [ValueChannel](ValueChannel) | The image's texture scaling |
| `textureScaleY` | [ValueChannel](ValueChannel) | The image's texture scaling |

**Remarks**

`anchorMinX, anchorMinY, anchorMaxX, anchorMaxY` will affect how `width` and `height` will convert into actual size of the object.

`pivotX, pivotY` will affect how `translationX` and `translationY` will convert into actual position of the object.

`alpha` will determine the opacity of all images and texts parented to this controller.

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

[ImageController](ImageController)

**Remarks**

A copied controller will never be persistent.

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