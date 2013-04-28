I want to develop this page into a walk-through that shows the steps involved in creating and getting animated characters into a unity scene.  My understanding is that these steps include the following.

1. Create a mesh (or getting a predefined one).
1. Texture the mesh by defining a UV map between vertices in the mesh and points in a texture (or getting a predefined one).
1. Create a skeleton (or get a predefined one).
1. Skin the skeleton with the textured mesh (or get a predefined skin).  A skin is a weighted relation between the vertices in the mesh and the bones. Each vertex is assigned 1 to 4 bones with associated weights that sum to 1.  (Each weight is between 0 and 1.) 
1. Create animated sequences for the skeleton (or get predefined ones).
1. Create a unity project.
1. Import the animated skinned mesh into the project as a character asset. (I believe this results in more than one asset.)
1. Create a scene with a ground surface and a fixed camera.
1. Create a game object in the scene.
1. Associated the game object with the animated character by attaching one or more components to the game object.
1. Make the game object a player character by adding a character controller component to the game object.
1. Add other components as needed to render the appropriate animations based on user input.  

The fixed camera will let us see the result of user input when the game runs.