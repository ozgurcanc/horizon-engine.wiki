## Inherited Properties

* ### gameObject
`public GameObject gameObject`

The game object that the component is attached to. (ReadOnly)

* ### enabled
`public bool enabled`

Defines whether the component is active.

## Virtual Methods

* ### Update
`public virtual void Update()`

Called in every frame if component is enabled.

* ### Start
`public virtual void Start()`

Called in the first frame in which it is enabled in the scene.

* ### OnEnable
`public virtual void OnEnable()`

Called when component becomes active in the scene. To be active in the scene, component should be enabled and game object should be active in hiearachy.

* ### OnDisable
`public virtual void OnDisable()`

Called when component becomes inactive in the scene. To be inactive in the scene, component should be disabled or game object should be inactive in hierarchy.

* ### OnMouseEnter
`public virtual void OnMouseEnter()`

Called when mouse enters the game object's collider.

* ### OnMouseExit
`public virtual void OnMouseExit()`

Called when mouse exits the game object's collider.

* ### OnMouseOver
`public virtual void OnMouseOver()`

Called in every frame while mouse is over the game object's collider.

* ### OnMouseDown
`public virtual void OnMouseDown()`

Called when mouse is pressed while it is over the game object's collider.

* ### OnMouseDrag
`public virtual void OnMouseDrag()`

Called in every frame that mouse is held pressed.

* ### OnMouseUp
`public virtual void OnMouseUp()`

Called when mouse is released.

* ### OnCollisionBegin
`public virtual void OnCollisionBegin(Collision collision)`

Called when collider starts colliding with other collider.

* ### OnCollisionStay
`public virtual void OnCollisionStay(Collision collision)`

Called in every frame that collider is colliding with other collider.

* ### OnCollisionEnd
`public virtual void OnCollisionEnd(Collider collider)`

Called when collider stops colliding with other collider.