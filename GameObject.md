## Properties

* ### activeInHierarchy 
`public bool activeInHierarchy`

Defines whether the game object is active in the scene. (ReadOnly)

* ### activeSelf
`public bool activeSelf`

Defines whether the game object is active in locally.

* ### childCount 
`public int childCount`

Number of children the game object has. (ReadOnly)

* ### position
`public Vector2 position`

Position of the game object in world space.

* ### rotation
`public float rotation`

Rotation of the game object in world space.

* ### size
`public Vector2 size`

Size of the game object in world space.

* ### parent
`public GameObject parent`

Defines parent of the game object. 

* ### name
`public string name`

Defines name of the game object. 

* ### layer
`public Layer layer`

Layer of the game object. 

## Methods

* ### AddComponent
`public T AddComponent<T>()`

Add T component to the game object.

* ### RemoveComponent
`public T AddComponent<T>()`

Remove T component of the game object.

* ### GetComponent
`public T GetComponent<T>()`

Returns T component if the game object has, return null if it does not.

* ### GetChild
`public GameObject GetChild(int index)`

Returns child game object by index. Returns null, if it has no child or index is greater than child count.

`public GameObject GetChild(string name)`

Returns first child game object by name. Returns null, if it has no child or has no child with that name.

* ### DetachChildren
`public void DetachChildren()`

Unparents all child game objects.

* ### IsChildOf
`public bool IsChildOf(GameObject parent)`

Returns whether it is child of given game object.

* ### DontDestroyOnLoad
`public void DontDestroyOnLoad()`

Makes the game object do not destroy while changing scenes.

