**Descriptions**

Define changing string values. Has static methods that allow for creation of string channels.

**Remarks**

_

## Properties
| Name | Type | Description |
| - | - | - |
| `keyCount` | number | The number of keys added to this channel |

## Methods
---
### create()

**Descriptions**

Create a new StringChannel.

**Return types**

[StringChannel](StringChannel)

**Remarks**

_

**Example**
```lua
local channel = StringChannel.create().addKey(0, "My string")
```

---
### constant()

**Descriptions**

Create a constant key channel.

**Return types**

[StringChannel](StringChannel)

**Remarks**

You can actually key constant key channels so they aren't really constant. This is just a shortcut.

**Example**
```lua
txtController.text = StringChannel.constant("Hey")
```

---
### valueAt(timing)

**Descriptions**

Returns the string value calculated at `timing`.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `timing` | number | Timing value to calculate at |

**Return types**

string

**Remarks**

_

**Example**
```lua
local channel = StringChannel.create().addKey(0, "Hello").addKey(1000, "World")
log(channel.valueAt(500))
```

---
### addKey(timing, value, easing = "inconstant")

**Descriptions**

Add a key to the channel.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `timing` | number | Timing of the key |
| `value` | string | String value of the key |
| `easing` | string | Easing of the key |

**Return types**

[StringChannel](StringChannel)

**Remarks**

`easing` is used to blend two string values together in a type-writter like effect.

This method return the channel itself, which allows chaining `addKey()` together.

**Example**
```lua
local channel = StringChannel.create().addKey(0, "Hello").addKey(1000, "World")
```

---
### removeKeyAtTiming(timing)

**Descriptions**

Remove a key with the exact timing.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `timing` | number | Timing of the key to remove |

**Return types**

[StringChannel](StringChannel)

**Remarks**

Currently if there are multiple keys with the same timing, this only removes the first one.

**Example**
```lua
local channel = StringChannel.create().addKey(0, "Hello").addKey(1000, "World")
channel.removeKeyAtTiming(1000)
```

---
### removeKeyAtIndex(index)

**Descriptions**

Removess the index-th key.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `index` | number | Index of the key to remove |

**Return types**

[StringChannel](StringChannel)

**Remarks**

_

**Example**
```lua
local channel = StringChannel.create().addKey(0, "Hello").addKey(1000, "World")
channel.removeKeyAtIndex(2) -- remove the "World" key
```