**Descriptions**

Controller for the Motion Blur effect.

**Remarks**

_

## Properties
---
| Name | Type | Activation string |
| - | - | - |
| `shutterAngle` | [ValueChannel](ValueChannel) | `"shutterangle"` |
| `sampleCount` | [ValueChannel](ValueChannel) | `"samplecount"` |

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