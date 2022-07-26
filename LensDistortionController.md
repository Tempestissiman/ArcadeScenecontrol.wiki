**Descriptions**

Controller for Lens Distortion effect.

**Remarks**

_

## Properties
---
| Name | Type | Activation string |
| - | - | - |
| `intensity` | [ValueChannel](ValueChannel) | `"intensity"` |
| `intensityX` | [ValueChannel](ValueChannel) | `"intensityx"` |
| `intensityY` | [ValueChannel](ValueChannel) | `"intensityy"` |
| `centerX` | [ValueChannel](ValueChannel) | `"centerx"` |
| `centerY` | [ValueChannel](ValueChannel) | `"centery"` |
| `scale` | [ValueChannel](ValueChannel) | `"scale"` |

**Remarks**

In order for a property to take effect, `enabledEffect(effects)` method must be called with `effects` being a table containing the relevant activation strings.

## Methods
---
### enableEffect(effects)

**Descriptions**

Enable effect based on passed in activation strings.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `effects` | Table of string | Table containing activation string of effects |

**Return types**

nil

**Remarks**

_