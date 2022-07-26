**Descriptions**

Controller for Auto Exposure effect.

**Remarks**

_

## Properties
---
| Name | Type | Activation string |
| - | - | - |
| `filteringFrom` | [ValueChannel](ValueChannel) | `"filtering"` |
| `filteringTo` | [ValueChannel](ValueChannel) | `"filtering"` |
| `minLuminance` | [ValueChannel](ValueChannel) | `"minLuminance"` |
| `maxLuminance` | [ValueChannel](ValueChannel) | `"minLuminance"` |
| `keyValue` | [ValueChannel](ValueChannel) | `"keyvalue"` |
| `speedUp` | [ValueChannel](ValueChannel) | `"speedup"` |
| `speedDown` | [ValueChannel](ValueChannel) | `"speeddown"` |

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
### setEyeAdaptation(mode)

**Descriptions**

Set the eye adaptation mode

**Parameters**
| Name | Type | Description |
| - | - | - |
| `mode` | number | 0 = Progressive, 1 = Fixed |

**Return types**

nil

**Remarks**

_