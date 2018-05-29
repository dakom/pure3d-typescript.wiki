Tentative plan:

* Mark skin nodes with new NodeKind.SKIN
* Data gets loaded into data, with id set on the root mesh
* Updates are done by looking at mesh's children for any Skin nodes

Temp - get rid of `skeleton` in GltfSkin type