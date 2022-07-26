**Descriptions**

A class for conversion between color spaces.

**Remarks**

_

## Methods
---
### RGBAToHex(rgba)

**Descriptions**

Convert a color to a hex value representation in the form `#RRGGBBAA`.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `rgba` | [RGBA](RGBA) | The color to convert |

**Return types**

string

**Remarks**

_

### RGBAToHex(r, g, b, a)

**Descriptions**

Convert a color to a hex value representation in the form `#RRGGBBAA`.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `r` | number | The red component (0-255) |
| `g` | number | The green component (0-255) |
| `b` | number | The blue component (0-255) |
| `a` | number | The alpha component (0-255) |

**Return types**

string

**Remarks**

_

---
### HexToRGBA(hex)

**Descriptions**

Convert hex value representation in the form `#RRGGBBAA` to a color.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `hex` | string | The string to convert |

**Return types**

[RGBA](RGBA)

**Remarks**

_

---
### HSVAToHex(hsva)

**Descriptions**

Convert a color to a hex value representation in the form `#RRGGBBAA`.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `hsva` | [HSVA](HSVA) | The color to convert |

**Return types**

string

**Remarks**

_

### HSVAToHex(h, s, v, a)

**Descriptions**

Convert a color to a hex value representation in the form `#RRGGBBAA`.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `h` | number | The hue component (0-360) |
| `s` | number | The saturation component (0-1) |
| `v` | number | The brightness component (0-1) |
| `a` | number | The alpha component (0-1) |

**Return types**

string

**Remarks**

_

---
### HexToHSVA(hex)

**Descriptions**

Convert hex value representation in the form `#RRGGBBAA` to a HSVA color.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `hex` | string | The string to convert |

**Return types**

[HSVA](HSVA)

**Remarks**

_

---
### RGBAToHSVA(rgba)

**Descriptions**

Convert a color from RGBA color space to HSVA color space.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `hex` | string | The string to convert |

**Return types**

[HSVA](HSVA)

**Remarks**

_

---
### RGBAToHSVA(r, g, b, a)

**Descriptions**

Convert a color from RGBA color space to HSVA color space.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `r` | number | The red component (0-255) |
| `g` | number | The green component (0-255) |
| `b` | number | The blue component (0-255) |
| `a` | number | The alpha component (0-255) |

**Return types**

[HSVA](HSVA)

**Remarks**

_

---
### HSVAToRGBA(hsva)

**Descriptions**

Convert a color from HSVA color space to RGBA color space.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `hsva` | [HSVA](HSVA) | The color to convert |

**Return types**

[RGBA](RGBA)

**Remarks**

_

---
### HSVAToRGBA(h, s, v, a)

**Descriptions**

Convert a color from HSVA color space to RGBA color space.

**Parameters**
| Name | Type | Description |
| - | - | - |
| `h` | number | The hue component (0-360) |
| `s` | number | The saturation component (0-1) |
| `v` | number | The brightness component (0-1) |
| `a` | number | The alpha component (0-1) |

**Return types**

[RGBA](RGBA)

**Remarks**

_