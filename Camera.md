
## Properties

* ### backgroundColor
`public Color backgroundColor`

Background color of the scene.

* ### position
`public Vector2 position`

Position of the camera and game object.

* ### rotation
`public float rotation`

Rotation of the camera and game object.

* ### width
`public float width`

How wide is camera view in world space. 

* ### height
`public float height`

How high is camera view in world space. 

* ### renderTarget
`public RenderTexture renderTarget`

Texture target to render scene. Null means camera renders to main display.

## Inherited Properties

* ### gameObject
`public GameObject gameObject`

The game object that the component is attached to. (ReadOnly)

* ### enabled
`public bool enabled`

Defines whether the component is active.

## Methods

* ### WorldToScreenPoint
`public Vector2 WorldToScreenPoint(Vector2 position)`

Transforms a point from world space to screen space.

* ### ScreenToWorldPoint
`public Vector2 ScreenToWorldPoint(Vector2 position)`

Transforms a point from screen space to world space.

* ### CullLayer
`public void CullLayer(Layer layer, bool cull = true)`

When cull is true, camera do not render game objects having given layer.
