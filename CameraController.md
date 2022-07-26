**Descriptions**

Controller for the camera.

**Remarks**

Inherited from [Controller](Controller)

## Properties
---
| Name | Type | Description |
| - | - | - |
| `isPersistent` | bool | Whether or not this controller is persistent, which is always true. |
| `active` | [ValueChannel](ValueChannel) | Value 1 means object is enabled, 0 means object is disabled |
| `translationX` | [ValueChannel](ValueChannel) | The camera's position |
| `translationY` | [ValueChannel](ValueChannel) | The camera's position |
| `translationZ` | [ValueChannel](ValueChannel) | The camera's position |
| `rotationX` | [ValueChannel](ValueChannel) | The camera's rotation |
| `rotationY` | [ValueChannel](ValueChannel) | The camera's rotation |
| `rotationZ` | [ValueChannel](ValueChannel) | The camera's rotation |
| `scaleX` | [ValueChannel](ValueChannel) | The camera's scaling |
| `scaleY` | [ValueChannel](ValueChannel) | The camera's scaling |
| `scaleZ` | [ValueChannel](ValueChannel) | The camera's scaling |
| `fieldOfView` | [ValueChannel](ValueChannel) | The camera's field of view |
| `tiltFactor` | [ValueChannel](ValueChannel) | How much the camera should tilt when an arc intersects with judgement plane |

**Remarks**

_


## Methods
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