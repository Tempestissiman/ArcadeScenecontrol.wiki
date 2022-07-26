**Descriptions**

Controller for Grain effect.

**Remarks**

_

## Properties
---
| Name | Type | Activation string |
| - | - | - |
| `intensity` | [ValueChannel](ValueChannel) | `"intensity"` |
| `size` | [ValueChannel](ValueChannel) | `"size"` |
| `lumContrib` | [ValueChannel](ValueChannel) | `"lumcontrib"` |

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
### setColored(mode)

**Descriptions**

Set the effect Colored mode.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `mode` | boolean | Whether to turn on Colored mode |

**Return types**

nil

**Remarks**

_