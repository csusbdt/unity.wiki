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
  - scene

Unity installs with a collection of assets referred to as the _standard assets_,
which can be imported into any project.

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

- A scene is stored in your project as a document.
- A scene is used to implement one of the following tasks.
  - Provide a virtual world for the player (level or map).
  - Provide a game menu (such as an inventory screen or options screen).
  - Present a cut scene.
  - Perform internal initialization (normally at game start up).
- A scene is a collection of interacting _game objects_.

## Game object

- Scenes are containers of game objects.
- Game objects are defined in scenes; their definitions appear within their scene documents.
- Game objects are created and destroyed along with their containing scenes.  QUESTION: if a game object is an instance of a prefab, can data be stored in the prefab, persisted across scenes, and thereby shared with other instances?
- A game object is either a top-level object or it is a child of another game object.
- _Game objects_ are containers of components.
- _Components_ provide behavior to game objects.
- All game objects have at least a transform component.
- A _transform_ component provides a location and orientation in space.
- The transform of a game object is relative to the transform of its parent.  
- Scripts are attached to game objects as components.  QUESTION: what is the life cycle of a game object and what functions in component scripts are called when?

## Prefab

- A _prefab_ is a template out of which game object instances are created and placed in a scene.  
- A prefab is an asset and is therefore located under the Assets folder.
- To create a prefab, you first create a game object in a scene, and then convert it to a prefab, after which it's definition is located within the Assets folder (as opposed to a scene file).
- Game objects that are instances of prefabs contain links to the original prefab.  This means that you can modify a given attribute for all instances of a prefab by modifying the attribute in the prefab.
- Sometimes when you add a new component to a prefab instance you break the link from the game object to the prefab.

## GUI

Unity uses [an immediate mode GUI](http://mollyrocket.com/861) as opposed to _retained mode_.
This means you check for GUI events in an update method that runs for each frame of animation.

## Editor

The editor's application window contains the following sub-windows, called _views_.

- The project view contains a tree view of the project assets.
- The hierarchy view contains a tree view of game objects in the currently selected scene.  
- The scene view shows the current scene.
- The game view is used to run the selected scene for testing.

To open the console window:

- Press _Shift Control C_

To open a scene:

- In the project view, locate a scene asset.
- Right click the scene and select open scene. 
- The hierarchy panel appears.

To view a game object:

- In the hierarchy panel, select a game object.
- Move the mouse arrow into the scene window.
- Press the _F_ key to center the scene viewing camera on the game object.
