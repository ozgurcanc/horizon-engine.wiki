Welcome to the Horizon Engine wiki!

## Developing Game

Executing below main code opens the editor. If it is the first time, it initializes a folder named "Project" into execution folder in order to keep track of development. 

```c#
[STAThread]
static void Main()
{
   var editor = new EditorApp();
   editor.Run();           
}
```

Editor has several windows such as:

* Game View
* Hierarchy
* Inspector
* Assets
* Animation
* Animator
* Sprite Editor

Scenes allow you to logically divide your game into parts. All entities in the scene are game objects. Components are the parts that you attach to game objects to gain functionalities. 

There are several built-in components such as:

* AudioSource (Audio component)
* Animator (Animation component)
* Rigidbody & BoxCollider & CircleCollider (Physics components)
* Camera & Text & Sprite (Graphics components)

Custom components can be implemented and attached to game objects by inherting from Behaviour class.

```c#
class Test : Behaviour
{
    public override void Update()
    {
         if (Input.IsKeyDown(Keys.Q)) gameObject.GetComponent<Rigidbody>().velocity = new Vector2(5f, 0f);
         if (Input.IsKeyDown(Keys.Z)) gameObject.AddComponent<Sprite>();
         if (Input.IsKeyDown(Keys.X)) Scene.CreateGameObject("TestObject");
         if (Input.IsKeyDown(Keys.C)) Application.Quit();
    }
}
```
## Releasing Game

At the end of the development, game can be built with below main code. 

```c#
[STAThread]
static void Main()
{
   // Parameter is the name of the initial scene of the game.
   var game = new GameApp("Main Scene");
   game.Run();         
}
```
## Dependencies

* [ImGui.NET](https://github.com/mellinoe/ImGui.NET)
* [Monogame.ImGui](https://github.com/dovker/Monogame.ImGui)
* [Newtonsoft.Json](https://www.newtonsoft.com/json)
* [SpriteFontPlus.MonoGame](https://github.com/rds1983/SpriteFontPlus)
* [MonoGame.Framework](https://github.com/MonoGame/MonoGame)


## Scripting API

> Classes

* [Animation](https://github.com/ozgurcanc/horizon-engine/wiki/Animation)
* [AnimatorController](https://github.com/ozgurcanc/horizon-engine/wiki/AnimatorController)
* [Application](https://github.com/ozgurcanc/horizon-engine/wiki/Application)
* [Asset](https://github.com/ozgurcanc/horizon-engine/wiki/Asset)
* [Audio](https://github.com/ozgurcanc/horizon-engine/wiki/Audio)
* [AudioClip](https://github.com/ozgurcanc/horizon-engine/wiki/AudioClip)
* [AudioSource](https://github.com/ozgurcanc/horizon-engine/wiki/AudioSource)
* [Behaviour](https://github.com/ozgurcanc/horizon-engine/wiki/Behaviour)
* [BoxCollider](https://github.com/ozgurcanc/horizon-engine/wiki/BoxCollider)
* [Camera](https://github.com/ozgurcanc/horizon-engine/wiki/Camera)
* [CircleCollider](https://github.com/ozgurcanc/horizon-engine/wiki/CircleCollider)
* [Collider](https://github.com/ozgurcanc/horizon-engine/wiki/Collider)
* [Collision](https://github.com/ozgurcanc/horizon-engine/wiki/Collision)
* [Component](https://github.com/ozgurcanc/horizon-engine/wiki/Component)
* [Font](https://github.com/ozgurcanc/horizon-engine/wiki/Font)
* [GameObject](https://github.com/ozgurcanc/horizon-engine/wiki/GameObject)
* [Graphics](https://github.com/ozgurcanc/horizon-engine/wiki/Graphics)
* [Input](https://github.com/ozgurcanc/horizon-engine/wiki/Input)
* [Physics](https://github.com/ozgurcanc/horizon-engine/wiki/Physics)
* [Random](https://github.com/ozgurcanc/horizon-engine/wiki/Random)
* [Renderer](https://github.com/ozgurcanc/horizon-engine/wiki/Renderer)
* [RenderTexture](https://github.com/ozgurcanc/horizon-engine/wiki/RenderTexture)
* [Rigidbody](https://github.com/ozgurcanc/horizon-engine/wiki/Rigidbody)
* [Scene](https://github.com/ozgurcanc/horizon-engine/wiki/Scene)
* [Sprite](https://github.com/ozgurcanc/horizon-engine/wiki/Sprite)
* [Text](https://github.com/ozgurcanc/horizon-engine/wiki/Text)
* [Texture](https://github.com/ozgurcanc/horizon-engine/wiki/Texture)
* [Time](https://github.com/ozgurcanc/horizon-engine/wiki/Time)

> Enumerations
* [ForceMode](https://github.com/ozgurcanc/horizon-engine/wiki/ForceMode)
* [Layer](https://github.com/ozgurcanc/horizon-engine/wiki/Layer)
* [PhysicsMaterialBlendMode](https://github.com/ozgurcanc/horizon-engine/wiki/PhysicsMaterialBlendMode)
