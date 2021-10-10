
## Static Properties

* ### name
`public static string name`

Name of the current scene. (ReadOnly)

* ### mainCamera
`public static Camera mainCamera`

Main active camera of the current scene. (ReadOnly)

## Static Methods

* ### Load
`public static void Load(string name)`

Loads the scene by given name.

* ### CreateGameObject
`public static GameObject CreateGameObject(string name = "GameObject")`

Creates new game object with given name.

* ### Find
`public static GameObject Find(string name)`

Returns first game object with given name.

* ### Clone
`public static GameObject Clone(GameObject gameObject)`

Clones and returns the given game object.

* ### Destroy
`public static void Destroy(GameObject gameObject)`

Destroys the given game object.


