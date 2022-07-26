**Descriptions**

Controller for Chromatic Aberration effect.

**Remarks**

_

## Properties
---
| Name | Type | Activation string |
| - | - | - |
| `temperature` | [ValueChannel](ValueChannel) | `"temperature"` |
| `tint` | [ValueChannel](ValueChannel) | `"tint"` |
| `colorR` | [ValueChannel](ValueChannel) | `"colorfilter"` |
| `colorG` | [ValueChannel](ValueChannel) | `"colorfilter"` |
| `colorB` | [ValueChannel](ValueChannel) | `"colorfilter"` |
| `colorA` | [ValueChannel](ValueChannel) | `"colorfilter"` |
| `colorH` | [ValueChannel](ValueChannel) | `"hueshift"` |
| `colorS` | [ValueChannel](ValueChannel) | `"saturation"` |
| `colorV` | [ValueChannel](ValueChannel) | `"brightness"` |
| `contrast` | [ValueChannel](ValueChannel) | `"contrast"` |
| `mixerRedOutRedIn` | [ValueChannel](ValueChannel) | `"mixerredoutredin"` |
| `mixerRedOutBlueIn` | [ValueChannel](ValueChannel) | `"mixerredoutbluein"` |
| `mixerRedOutGreenIn` | [ValueChannel](ValueChannel) | `"mixerredoutgreenin"` |
| `mixerGreenOutRedIn` | [ValueChannel](ValueChannel) | `"mixergreenoutredin"` |
| `mixerGreenOutBlueIn` | [ValueChannel](ValueChannel) | `"mixergreenoutbluein"` |
| `mixerGreenOutGreenIn` | [ValueChannel](ValueChannel) | `"mixergreenoutgreenin"` |
| `mixerBlueOutRedIn` | [ValueChannel](ValueChannel) | `"mixerblueoutredin"` |
| `mixerBlueOutBlueIn` | [ValueChannel](ValueChannel) | `"mixerblueoutbluein"` |
| `mixerBlueOutGreenIn` | [ValueChannel](ValueChannel) | `"mixerblueoutgreenin"` |
| `liftX` | [ValueChannel](ValueChannel) | `"lift"` |
| `liftY` | [ValueChannel](ValueChannel) | `"lift"` |
| `liftZ` | [ValueChannel](ValueChannel) | `"lift"` |
| `liftW` | [ValueChannel](ValueChannel) | `"lift"` |
| `gammaX` | [ValueChannel](ValueChannel) | `"gamma"` |
| `gammaY` | [ValueChannel](ValueChannel) | `"gamma"` |
| `gammaZ` | [ValueChannel](ValueChannel) | `"gamma"` |
| `gammaW` | [ValueChannel](ValueChannel) | `"gamma"` |
| `gainX` | [ValueChannel](ValueChannel) | `"gain"` |
| `gainY` | [ValueChannel](ValueChannel) | `"gain"` |
| `gainZ` | [ValueChannel](ValueChannel) | `"gain"` |
| `gainW` | [ValueChannel](ValueChannel) | `"gain"` |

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
### setCurve(name, zeroValue, loop, bounds, xVals, yVals)

**Descriptions**

Modify the curve specified by `name`

**Parameters**
| Name | Type | Description |
| - | - | - |
| `name` | string | The name of the curve to modify |
| `zeroValue` | number | The value to return when the curve has no keyframe |
| `loop` | boolean | Whether or not to loop this curve |
| `bounds` | XY | The curve bounds |
| `xVals` | Table of number | The table of x coordinates of the curve's keys |
| `yVals` | Table of number | The table of y coordinates of the curve's keys |

**Return types**

`xVals` and `yVals` must have the same length.

`name` can be one of the following:
- `"master"`
- `"red"`
- `"blue"`
- `"green"`
- `"huevshue"`
- `"huevssat"`
- `"lumvssat"`
- `"satvssat"`

**Remarks**

_