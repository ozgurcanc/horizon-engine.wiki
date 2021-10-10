
## Static Properties

* ### gravity
`public static Vector2 gravity`

The gravity applied to all rigidbodies in the scene.

* ### defaultFriction
`public static float defaultFriction`

Default friction value in collisions when the collider has no physics material. Value can be from 0 to 1.

* ### defaultRestitution
`public static float defaultRestitution`

Default restitution value in collisions when the collider has no physics material. Value can be from 0 to 1.

* ### frictionBlendMode
`public static PhysicsMaterialBlendMode frictionBlendMode`

How to blend friction values of the colliders while resolving collisions.

* ### restitutionBlendMode
`public static PhysicsMaterialBlendMode restitutionBlendMode`

How to blend restitution values of the colliders while resolving collisions.

## Static Methods

* ### IgnoreLayerCollision
`public static void IgnoreLayerCollision(Layer layer1, Layer layer2, bool ignore = true)`

Makes the collision system ignore all collisions between layer1 and layer2. If ignore is true, collisions will be ignored. If ignore is false, collisions will occur.

