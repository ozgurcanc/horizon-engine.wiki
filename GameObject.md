Base class for all objects in a scene.
## Properties

* ### activeInHierarchy 
`public bool activeInHierarchy (ReadOnly)`

specifies whether the GameObject is active in the scene.

* ### activeSelf
`public bool activeSelf`

specifies whether the GameObject is active in locally in the scene.

* ### childCount 
`public int childCount (ReadOnly)`

specifies number of children the GameObject has.

* ### position
`public Vector2 position`

specifies position of the GameObject in world space.

* ### rotation
`public float rotation`

specifies rotation of the GameObject in world space.

* ### size
`public Vector2 size`

specifies size of the GameObject in world space.

* ### parent
`public GameObject parent`

specifies parent of the GameObject. 

* ### name
`public string name`

specifies name the GameObject. 

* ### layer
`public Layer layer`

specifies layer of the GameObject. 

## Methods

* ### AddComponent
`public T AddComponent<T>()`

Add T component to the GameObject.

* ### RemoveComponent
`public T AddComponent<T>()`

Remove T component of the GameObject.

* ### GetComponent
`public T GetComponent<T>()`

Returns T component if the GameObject has, return null if it does not.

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

