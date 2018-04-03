## Overview

This page contains my notes on Blender.

## Basic Concepts

- __3D Cursor__ This is a point that looks like a target in 3D windows. Left clicking in a 3D window changes the location of the 3D cursor.
- __Edit mode__ Operations apply to components of a selected object.
- __Object mode__ Operations apply to selected objects.
- __Sticky vertices__ UV coordinates are stored with vertices.
- __UV faces__ UV coordinates are stored with faces.

## Keyboard Commands

- __Ctr-Up__ Toggle window full screen on and off.
- __Space__ Open toolbox.
- __G__ Translate (move)
- __R__ Rotate.
- __S__ Scale.
- __Tab__ Toggle between object and edit modes.
- __X__ Delete
- __A__ Toggle selection between all and none.
- __Shift + S__ Open snap menu.
- __B__ Box select.

## Mouse Commands

- __left click__ Set 3D cursor.
- __right click__ Select object.
- __shift + right click__ Accumulate select.
- __alt + left drag__ Rotate object around its pivot.

## Per-Face UV Texturing

The following procedure was taken from [the MFace object](http://www.blender.org/documentation/249PythonDoc/Mesh.MFace-class.html).

- Select the mesh.
- Enter face select mode (press f) and select face(s).
- In the UV/Image Editor window, load or select an image.
- Adjust until the UV coordinates are where you want them. (In the 3D window, the 'u' key opens a menu of default UV choices and the 'r' key lets you rotate the UV coords.)
- Leave face select mode (press f).