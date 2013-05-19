## Asset

In Unity, the term _asset_ describes an artifact that is used to build games.  

Assets created outside of the Unity editor include the following.
  - texture (an image)
  - 3D model (from Blender, Maya, etc.)
  - light (I don't know what this is.)
  - audio source (sound file)
  - level geometry (mesh created in Blender, etc.)
  - script (written in C#, Unity Javascript or Boo)

Assets created inside of the Unity editor include the following.
  - prefab

## Project

In Unity, a project is a folder that contains the following subfolders. __QUESTION: what is stored in these folders?__

- _Assets_ 
- _Library_
- _ProjectSettings_

The recommendation from the Unity 3D Platformer tutorial is to name asset subfolders according to function as opposed to asset type.  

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

- Game objects live in scenes.  __QUESTION: are game objects local to scenes? or can they be passed between scenes? In other words, are they created and destroyed along with their containing scenes?__
- _Game objects_ are containers of components. 
- _Components_ provide behavior to game objects.
- All game objects have at least a transform component.
- A _transform_ component provides a location and orientation in space.
- Scripts are attached to game objects as components.
- A game object can be a child of another game object.
- The transform of a game object is relative to the transform of its parent.  

## Prefab

A _prefab_ is a pre-fabricated game object that acts like a template out of which other game object instances are created and placed in a scene.

Game object instances of prefabs in scenes contain links to the original prefab.  This means that you can modify a given attribute for all instances of a prefab by modifying the attribute in the prefab.

Sometimes when you add a new component to a prefab instance you break the link from the game object to the prefab. __QUESTION: Does this mean Unity will clone the prefab so that your game object becomes independent of the prefab?__

## GUI

Unity uses [an immediate mode GUI](http://mollyrocket.com/861).

## Editor

There are 3 panels in the editor as follows.

- The project panel contains a tree view of the project assets.
- The hierarchy panel contains a tree view of game objects in the current scene.  
- The view panel shows the current scene.

To open the console window:

- Press _Shift Control C_

To open a scene:

- In the project panel, expand the scene node.
- Right click a scene and select open scene. 
- The hierarchy panel appears.

To view a game object:

- In the hierarchy panel, select a game object.
- Move the mouse arrow into the scene window.
- Press the _F_ key to center the scene viewing camera on the game object.