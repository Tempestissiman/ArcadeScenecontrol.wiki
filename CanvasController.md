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
| `layer` | [StringChannel](StringChannel) | The sorting layer name of the canvas |
| `sort` | [ValueChannel](ValueChannel) | The sorting order within a layer of the canvas |
| `alpha` | [ValueChannel](ValueChannel) | The alpha of the canvas |
| `translationX` | [ValueChannel](ValueChannel) | The canvas's position |
| `translationY` | [ValueChannel](ValueChannel) | The canvas's position |
| `translationZ` | [ValueChannel](ValueChannel) | The canvas's position |
| `rotationX` | [ValueChannel](ValueChannel) | The canvas's rotation |
| `rotationY` | [ValueChannel](ValueChannel) | The canvas's rotation |
| `rotationZ` | [ValueChannel](ValueChannel) | The canvas's rotation |
| `scaleX` | [ValueChannel](ValueChannel) | The canvas's scaling |
| `scaleY` | [ValueChannel](ValueChannel) | The canvas's scaling |
| `scaleZ` | [ValueChannel](ValueChannel) | The canvas's scaling |
| `rectW` | [ValueChannel](ValueChannel) | The canvas's width |
| `rectH` | [ValueChannel](ValueChannel) | The canvas's height |
| `anchorMinX` | [ValueChannel](ValueChannel) | The canvas's anchor |
| `anchorMinY` | [ValueChannel](ValueChannel) | The canvas's anchor |
| `anchorMaxX` | [ValueChannel](ValueChannel) | The canvas's anchor |
| `anchorMaxY` | [ValueChannel](ValueChannel) | The canvas's anchor |
| `pivotX` | [ValueChannel](ValueChannel) | The canvas's pivot |
| `pivotY` | [ValueChannel](ValueChannel) | The canvas's pivot |

**Remarks**

`anchorMinX, anchorMinY, anchorMaxX, anchorMaxY` will affect how `width` and `height` will convert into actual size of the object.

`pivotX, pivotY` will affect how `translationX` and `translationY` will convert into actual position of the object.

`alpha` will determine the opacity of all images and texts parented to this controller.

## Methods
---
### copy()

**Description**

Create a copy of this controller, along with all of its chilren.

**Parameters**

_

**Return types**

[CanvasController](CanvasController)

**Remarks**

A copied controller will never be persistent.

**Example**
```lua
local sprite = Scene.createSprite("test.png")
sprite.setParent(Scene.worldCanvas)

local world = Scene.worldCanvas.copy()
```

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

**Example**
```lua
local trackChildren = Scene.track.getChildren()
for i, channel in ipairs(trackChildren) do
    channel.colorA = Channel.constant(0)
end
```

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

**Example**
```lua
local canvas = Scene.createCanvas()
local text = Scene.createText()
text.setParent(canvas)
```