# GameObject
Base class for all objects in a scene.
## Properties

* **public bool activeInHierarchy (ReadOnly)**

specifies whether the GameObject is active in the scene.

* **public bool activeSelf**

specifies whether the GameObject is active in locally in the scene.

* **public int childCount (ReadOnly)**

specifies number of children the GameObject has.

* **public Vector2 position**

specifies position of the GameObject in world space.

* **public float rotation**

specifies rotation of the GameObject in world space.

* **public Vector2 size**

specifies size of the GameObject in world space.

* **public GameObject parent**

specifies parent of the GameObject. 

* **public string name**

specifies name the GameObject. 

* **public Layer layer**

specifies layer of the GameObject. 

## Methods

* **public T AddComponent<T>()**

Add a component to the GameObject.

* ### RemoveComponent
`public T AddComponent<T>()`

Remove a component of the GameObject.


