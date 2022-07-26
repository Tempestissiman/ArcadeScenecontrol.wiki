**Descriptions**

Controller for Chromatic Aberration effect.

**Remarks**

_

## Properties
---
| Name | Type | Activation string |
| - | - | - |
| `intensity` | [ValueChannel](ValueChannel) | `"intensity"` |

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
### setFastMode(mode)

**Descriptions**

Set the fast mode state

**Parameters**
| Name | Type | Description |
| - | - | - |
| `mode` | boolean | Whether to turn on fast mode |

**Return types**

nil

**Remarks**

_