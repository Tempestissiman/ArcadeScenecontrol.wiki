**Descriptions**

Controller for the Motion Blur effect.

**Remarks**

_

## Properties
---
| Name | Type | Activation string |
| - | - | - |
| `colorR` | [ValueChannel](ValueChannel) | `"color"` |
| `colorG` | [ValueChannel](ValueChannel) | `"color"` |
| `colorB` | [ValueChannel](ValueChannel) | `"color"` |
| `colorA` | [ValueChannel](ValueChannel) | `"color"` |
| `colorH` | [ValueChannel](ValueChannel) | `"color"` |
| `colorS` | [ValueChannel](ValueChannel) | `"color"` |
| `colorV` | [ValueChannel](ValueChannel) | `"color"` |
| `centerX` | [ValueChannel](ValueChannel) | `"center"` |
| `centerY` | [ValueChannel](ValueChannel) | `"center"` |
| `intensity` | [ValueChannel](ValueChannel) | `"intensity"` |
| `smoothness` | [ValueChannel](ValueChannel) | `"smoothness"` |
| `roundness` | [ValueChannel](ValueChannel) | `"roundness"` |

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

---
### setRounded(mode)

**Descriptions**

Set the Rounded mode state.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `mode` | bool | Whether to turn on Rounded mode |

**Return types**

nil

**Remarks**

_