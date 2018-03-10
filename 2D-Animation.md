__THIS IS OLD AND OUTDATED.__

The following notes derived from [this video](http://www.youtube.com/watch?v=DZucUpZtg2U).

Create a new project.  It is not necessary to include any pre-supplied asset packages.

Change camera position to (0, 0, -10).  The facing direction in Unity is positive z, so the camera faces the XY plane, where positive X faces to the right and positive Y faces up.

Edit render settings and set ambient light to white.

Create a game object called Player.

Copy an sprite image into the assets folder.  Name it Player-Tex.

Select the asset texture so that its properties are displayed in the inspector.

Set the texture type to advanced.
Set Non Power of 2 to _none_.
Turn off mipmap generation.
Set the wrap mode to clamp.
Set the filter mode to point.
Set the format to RGBA 32 bit.
Hit apply.

Create a material asset.  Call it Player-Mat.  Assign Player-Tex to Player-Mat.

Assign Player-Mat to element0 of the materials list in mesh renderer of the Player object.

Change the tiling and offset in Player-Mat to get the first frame to render on the Player cube.

Set the shader in Player-Mat to transparent/cutout/diffuse.  Adjust alpha cutoff as needed.


