To create a new Open World Builder project, just open OWB or go to File &rarr; New Project
Next, save your new project by going to File &rarr; Save Project.

## Content
Your project should have an associated content folder which contains all of the visual assets you will need to build levels. Recommended is to put a "content" folder next to the .owbproject file and put all of your meshes, textures, etc inside that folder.
In the Project Settings window (Window &rarr; Project Settings), click the "Browse" button next to the Content Path field and select your content folder.

All content in this folder will be visible under the "Content" dropdown in the project browser (Window &rarr; Project Browser)

## Levels
Levels are visible under the "Levels" dropdown in the project browser. On disk, they will be saved as .owblevel files in a "levels" folder next to the .owbproject file.

To save a new level, first give it a name by selecting the root scene node in the hierarchy (Window &rarr; Hierarchy) and change the "name" field in the inspector (Window &rarr; Inspector). Then, press CTRL-S or go to File &rarr; Save Level.

To open an existing level, find the level in the Levels dropdown and double-click its name.

## Scene View
The scene view (Window &rarr; Scene) shows a visual representation of your level you can navigate in first person, manipulate nodes, etc.

To navigate the view, hold the right mouse button down to rotate the camera & use WASD+EQ keys to navigate. The scroll wheel can be used to change the movement speed of the camera.

To manipulate nodes, select a node in the hierarchy. A translate handle should appear on top of the node. This can be switched to the node's local space or world space by using the "Local Space" checkbox in the upper left corner of the Scene window.

When not navigating the camera with right mouse button, you can use W to activate the translate handle, E to activate the rotate handle, or R to activate the scale handle.

## Nodes
In general, you can add new nodes to the scene with the Nodes menu. Without any nodes selected, a new node will simply be added to the root level node. Otherwise, if you have a node selected, the new node will be added as a child. You can select a node by clicking on it, and you can delete the selected node by pressing the Delete key.

### Node
The basic Node is simply an empty invisible object. You can use it as a container for other nodes (like a folder).

### Lights (Directional Light / Point Light / Spot Light)
These nodes add a light to the scene which can be used to illuminate other nodes

### Spline
The spline node allows you to add an invisible cubic bezier spline to your scene. Add new control points in the inspector, and use the transform handles in the scene window to manipulate them. The scale handle can be used to change a control point's weight.

### Brush
The brush node gives you a simple but relatively powerful interface for creating a convex 3D shape out of clipping planes. Imagine each plane "cutting away" at your shape. It was inspired by the way brushes work in the Quake engine. You can use this as a way to rapidly prototype level geometry without needing existing assets.

Each clipping plane can be selected in the inspector. You can manipulate the clipping plane in the scene window. In the inspector, you can also create new planes, determine whether each plane creates a visible face, and assign a texture to the face from your content folder.

### Static Mesh
Unlike the other node types, static meshes cannot be created from the Nodes menu. Instead, locate a mesh in the Content dropdown in the project browser (OBJ, GLTF, and GLB are supported), and drag them into the hierarchy (drop them onto any node to add the mesh as a child of that node).