# Scene

###### Descriptions

Holds references to internal controllers, and allows for controller creation.

###### Remarks
_

## Properties
---
| Name | Type | Description |
| - | - | - |
| `gameplayCamera` | [CameraController](CameraController) | The main camera |
| `combo` | [TextController](TextController) | The combo text |
| `score` | [TextController](TextController) | The score text |
| `jacket` | [ImageController](ImageController) | The song jacket |
| `title` | [TextController](TextController) | The title text |
| `composer` | [TextController](TextController) | The composer text |
| `difficultyText` | [TextController](TextController) | The difficulty name text |
| `difficultyBackground` | [ImageController](ImageController) | The difficulty background image |
| `hud` | [CanvasController](CanvasController) | The canvas containing the pause button and the info panel |
| `infoPanel` | [InfoPanelController](InfoPanelController) | The info panel |
| `pauseButton` | [PauseController](PauseController) | The pause button |
| `background` | [ImageController](ImageController) | The background image |
| `videoBackground` | [SpriteController](SpriteController) | The video background sprite |
| `track` | [TrackController](TrackController) | The main track |
| `singleLineL` | [SpriteController](SpriteController) | The left Memory Archives line |
| `singleLineR` | [SpriteController](SpriteController) | The right Memory Archives line |
| `skyInputLine` | [SpriteController](SpriteController) | The sky input line |
| `skyInputLabel` | [SpriteController](SpriteController) | The sky input label that displays "Sky Input" |
| `darken` | [SpriteController](SpriteController) | The background darken sprite (used internally) |
| `worldCanvas` | [CanvasController](CanvasController) | The world-space canvas |
| `screenCanvas` | [CanvasController](CanvasController) | The screen-space canvas |

## Methods

---
#### createSprite(imgPath, material = "default", newMaterialInstance = false)

###### Descriptions
Creates an sprite object and returns its controller.

###### Parameters
| Name | Type | Description |
| - | - | - |
| `imgPath` | string | The path to the image file |
| `material` | string | The image's blend mode. See [Blend modes](Blend-modes) |
| `newMaterialInstance` | boolean | Whether or not to create a new material instance |

###### Return types
[SpriteController](SpriteController)

###### Remarks
`newMaterialInstance` should be left to false unless you intend on changing its texture offset or scaling.

###### Example
```lua
local sprite = Scene.createSprite("test.jpg")
local sprite2 = Scene.createSprite("test2.png", "fastadd")
local sprite3 = Scene.createSprite("test3.png", "fastmultiply", true)
```

---
#### createImage(imgPath, material = "default", newMaterialInstance = false)

###### Descriptions
Creates an image object and returns its controller.

###### Parameters
| Name | Type | Description |
| - | - | - |
| `imgPath` | string | The path to the image file |
| `material` | string | The image's blend mode. See [Blend modes](Blend-modes) |
| `newMaterialInstance` | boolean | Whether or not to create a new material instance |

###### Return types
[ImageController](ImageController)

###### Remarks
`newMaterialInstance` should be left to false unless you intend on changing its texture offset or scaling.

###### Example
```lua
local img = Scene.createImage("test.jpg")
local img2 = Scene.createImage("test2.png", "fastadd")
local img3 = Scene.createImage("test3.png", "fastmultiply", true)
```

---
#### createCanvas(worldSpace = false)

###### Descriptions
Creates an world-space canvas or screen-space canvas and returns its controller.

###### Parameters
| Name | Type | Description |
| - | - | - |
| `worldSpace` | boolean | Whether or not to create a world-space canvas |

###### Return types
[CanvasController](CanvasController)

###### Remarks
_

###### Example
```lua
local img = Scene.createCanvas() -- A screen-space canvas
local img = Scene.createCanvas(true)
```

---
#### createText(font = "default", fontSize = 40, lineSpacing = 1, alignment = "middlecenter")

###### Descriptions
Creates a text object and returns its controller.

###### Parameters
| Name | Type | Description |
| - | - | - |
| `font` | string | The font to use |
| `fontSize` | number | The font size of the text |
| `lineSpacing` | number | The line spacing of the text |
| `alignment` | string | How to align the text relative to its width and height |

###### Return types
[TextController](TextController)

###### Remarks
`font` must be a font already installed on the user's operating system.
`alignment` can be one of the following (case insensitive)
- `"upperleft"`
- `"uppercenter"`
- `"upperright"`
- `"middleleft"`
- `"middlecenter"`
- `"middleright"`
- `"lowerleft"`
- `"lowercenter"`
- `"lowerright"`

###### Example
```lua
local txt = Scene.createText()
local txt2 = Scene.createText("Forte")
local txt3 = Scene.createText("Wingdings", 50, 1, "middleleft")
```

---
#### createMesh(objPath, texturePath)

###### Descriptions
Creates a 3D mesh object and returns its controller.

###### Parameters
| Name | Type | Description |
| - | - | - |
| `objPath` | string | The path to the .obj file |
| `texturePath` | string | The path to the image texture file |

###### Return types
[MeshController](MeshController)

###### Remarks
Both `objPath` and `texturePath` are relative to the parent Scenecontrol folder, not the script that called this method.

###### Example
```lua
local mesh = Scene.createMesh("model.obj", "model.jpg")
```

---
#### getNoteGroup(tg)

###### Descriptions
Retrieves the note group controller of a timing group.

###### Parameters
| Name | Type | Description |
| - | - | - |
| `tg` | number | The timing group number |

###### Return types
[NoteGroupController](NoteGroupController)

###### Remarks
Returns nil if input number is an invalid timing group number.

###### Example
```lua
local mainTg = Scene.getNoteGroup(0)
addScenecontrol("myType", 0, function(cmd)
    local tg = Scene.getNoteGroup(cmd.timingGroup)
end)
```