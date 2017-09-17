# Import

## Importing Files
Re-Volt files can be imported via the File menu (File -> Import -> Re-Volt).  
There also is a button in the Re-Volt tab of the tool shelf of the 3D view.

## PRM
## Mesh Data
### Import
An object with the mesh will be linked to the current scene. Meshes consist of
quads and tris.  
### Export
N-gons will be triangulate by default. This can be disabled in the export
settings.

If your model is white in-game, you didn't assign any texture to it. Load a bmp onto your model in the U/V Image Editor and make sure all faces are assigned to it. _Alternatively_, select the _Use Number for Textures_ setting in the export settings.

The add-on does not (yet) export object scale. Make sure you applied the scale and rotation of the objects containing your 3D models. Do so with `CTRL` `A` and then select _Rotation & Scale_. Ensure by taking a look in the _Object_ tab of the Object Properties panel. Scale should be (1, 1, 1) and rotation should be (0, 0, 0)

## UV Map
### Export
The UV map of the mesh can be found on the default UV layer (UVMap).
### Export
Only the uv map called _UVMap_ will be exported.

## Vertex Colors
### Import
The vertex colors can be found on the Col and Alpha layers.  
On the alpha channel, white is fully transparent while black is opaque.
### Export
Only the layers _Col_ and _Alpha_ will be exported.

## Level of Detail (LOD)
### Import
If a PRM file includes mulitple meshes, all of them will be imported.  
A suffix will be appended to the mesh name ("|q0" is the highest quality,
"|q3 is a lower quality").  
A fake user will be assigned to them so they're not lost when saving the
file.

## Textures
### Import
If the imported mesh is a car mesh, the texture path will be taken from the
parameters.txt.
If it's a level file, the texture name will be generated from the polygon's
texture number and taken from the level folder.
If a texture file cannot be found, a 512x512 dummy texture will be generated.
If a texture with the same name already exist, it will be used instead.

The texture number is also written onto a bmesh integer layer. This layer can be
used instead of the texture on the tex layer for exporting.
### Export
To set the texture using this number layer, the _Use Number for Textures_
setting has to be set in the export settings.  
When exporting, the texture number will be taken from the layer instead of being
determined by the texture file assigned to the face.

## Face Type
### Import
The face types can be accessed with the Mesh properties which each have setter
and getter functions that operate on int layers via bmesh.  
The face type layer is called "Type".
There is a Re-Volt tab in the Tool panel of the 3D view that allows users
to set face properties in Edit mode.
### Export
All selected face type properties will be set when exporting.
