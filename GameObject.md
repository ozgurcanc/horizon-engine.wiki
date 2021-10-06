# GameObject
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

## **Methods**

* ### AddComponent
`public T AddComponent<T>()`

Add a component to the GameObject.

* ### RemoveComponent
`public T AddComponent<T>()`

Remove a component of the GameObject.


