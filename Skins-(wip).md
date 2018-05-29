Tentative plan:

* Mark skin nodes with new NodeKind.SKIN
* Skin nodes should extend GltfMeshNode (needs to get its geometry from both mesh and skin)
* Data gets loaded into data, with id set on the root mesh
* Updates are done by looking at mesh's children for any Skin nodes

Temp - get rid of `skeleton` in GltfSkin type