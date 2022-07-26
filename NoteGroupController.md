**Descriptions**

Controller for the main track.

**Remarks**

Inherited from [Controller](Controller)

## Properties
---
| Name | Type | Description |
| - | - | - |
| `isPersistent` | bool | Whether or not this controller is persistent |
| `active` | [ValueChannel](ValueChannel) | Value 1 means object is enabled, 0 means object is disabled |
| `translationX` | [ValueChannel](ValueChannel) | The note group's position |
| `translationY` | [ValueChannel](ValueChannel) | The note group's position |
| `translationZ` | [ValueChannel](ValueChannel) | The note group's position |
| `rotationX` | [ValueChannel](ValueChannel) | The note group's rotation |
| `rotationY` | [ValueChannel](ValueChannel) | The note group's rotation |
| `rotationZ` | [ValueChannel](ValueChannel) | The note group's rotation |
| `scaleX` | [ValueChannel](ValueChannel) | The note group's scaling |
| `scaleY` | [ValueChannel](ValueChannel) | The note group's scaling |
| `scaleZ` | [ValueChannel](ValueChannel) | The note group's scaling |
| `rotationIndividualX` | [ValueChannel](ValueChannel) | The note group's individual note's rotation |
| `rotationIndividualY` | [ValueChannel](ValueChannel) | The note group's individual note's rotation |
| `rotationIndividualZ` | [ValueChannel](ValueChannel) | The note group's individual note's rotation |
| `scaleIndividualX` | [ValueChannel](ValueChannel) | The note group's individual note's scaling |
| `scaleIndividualY` | [ValueChannel](ValueChannel) | The note group's individual note's scaling |
| `scaleIndividualZ` | [ValueChannel](ValueChannel) | The note group's individual note's scaling |
| `angleX` | [ValueChannel](ValueChannel) | The note group's angleX property |
| `angleY` | [ValueChannel](ValueChannel) | The note group's angleY property |
| `colorR` | [ValueChannel](ValueChannel) | The note group's color |
| `colorG` | [ValueChannel](ValueChannel) | The note group's color |
| `colorB` | [ValueChannel](ValueChannel) | The note group's color |
| `colorA` | [ValueChannel](ValueChannel) | The note group's color |
| `colorH` | [ValueChannel](ValueChannel) | Hue shift modification of the color |
| `colorS` | [ValueChannel](ValueChannel) | Saturation modification of the color |
| `colorV` | [ValueChannel](ValueChannel) | Brightness modification of the color |

**Remarks**

`angleX, angleY` are added on top of the base angleX and angleY value defined in the aff.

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