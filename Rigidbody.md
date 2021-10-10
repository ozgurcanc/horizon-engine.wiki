## Properties

* ### position
`public Vector2 position`

The position of the rigidbody and game object. 

* ### rotation
`public float rotation`

The rotation of the rigidbody and game object. 

* ### velocity
`public Vector2 velocity`

The velocity of the rigidbody. 

* ### angularVelocity
`public float angularVelocity`

The angular velocity of the rigidbody. 

* ### gravityScale
`public float gravityScale`

Controls scale of the gravity applied to rigidbody.

* ### linearDrag
`public float linearDrag`

Controls scale of the deceleration of the rigidbody due to friction in linear motion.

* ### angularDrag
`public float angularDrag`

Controls scale of the deceleration of the rigidbody due to friction in angular motion.

* ### mass
`public float mass`

The mass of the rigidbody. It is resistance to changes in linear velocity.

* ### inertia
`public float inertia`

The intertia of the rigidbody. It is resistance to changes in angular velocity.

## Inherited Properties

* ### gameObject
`public GameObject gameObject`

The game object that the component is attached to. (ReadOnly)

* ### enabled
`public bool enabled`

Defines whether the component is active.

## Methods

* ### AddForce
`public void AddForce(Vector2 force, ForceMode forceMode = ForceMode.Force)`

Applies force to rigidbody at its center of mass.

* ### AddTorque
`public void AddTorque(float torque, ForceMode forceMode = ForceMode.Force)`

Applies torque to rigidbody at its center of mass.

* ### AddForceAtPosition
`public void AddForceAtPosition(Vector2 force, Vector2 position, ForceMode forceMode = ForceMode.Force)`

Applies force to rigidbody at given position.