## Asset

The term _asset_ describes an artifact that can be a component used to build a game in Unity.  

Assets include artifacts created outside of Unity, such as the following.
  - texture (an image)
  - 3D model (from Blender, Maya, etc.)
  - light (I don't know what this is.)
  - audio source (sound file)
  - level geometry (mesh created in Blender, etc.)
  - script (written in C#, Unity Javascript or Boo)

Assets also include artifacts created within the Unity editor, such as the following.
  - prefab __QUESTION: can prefab be defined as a clonable game object prototype?__

Project assets are stored under a folder called _assets_.  The recommendation from the Unity 3D Platformer tutorial is to name subfolders according to function as opposed to asset type.  

The following are examples of good asset folder names.

- _Player_
- _Enemies_
- _Props_
- _Scenery_

The following are examples of bad asset folder names.

- _Textures_
- _Models_
- _Sound effects_

## Scene

In Unity, a _scene_ is a loadable unit, called a _map_ or _level_ in other game engines.

- A scene is a document.
- A scene is used to implement one of the following tasks.
  - Provide a virtual world for the player (level or map).
  - Provide a game menu (such as an inventory screen or options screen).
  - Present a cut scene.
  - Perform internal initialization (normally at game start up).
- A scene is a collection of interacting _game objects_.

## Game object

- Game objects live in scenes.  __QUESTION: are game objects local to scenes? or can they be passed between scenes? In other words, are they created and destroyed along with their containing scenes? __
- _Game objects_ are containers of components. 
- _Components_ provide behavior to game objects.
- All game objects have at least a transform component.
- A _transform_ component provides a location and orientation in space.
- Scripts are attached to game objects as components.
- A game object can be a child of another game object.
- The transform of a game object is relative to the transform of its parent.  

## Prefab

A _prefab_ is a pre-fabricated game object that acts like a template out of which other game object instances are created and placed in a scene.

Instances of prefabs in scenes contain links to the original prefab.  This means that you can modify the attributes of all game object instances from a prefab by modifying the corresponding attribute in their prefab.

Sometimes when you add a new component to a prefab instance you break the link from the game object to the prefab. __QUESTION: Does this mean Unity will clone the prefab so that your game object becomes independent of the prefab?__

## Editor

Inside the editor, _Shift-Control-C_ brings up the console window.

In the project panel, expand the scene node, right click theGame and select open scene.  The hierarchy panel appears.  In this panel, select spaceship, move mouse arrow into the scene window and press 'F' key to center the scene viewing camera on the spaceship.

The hierarchy panel contains a tree view of game objects in the current scene.  The view panel shows the current scene.  The project panel contains a tree view of the project assets.