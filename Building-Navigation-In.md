# Building Navigation In

Navigation is a bit quirky in 2D Unity.  In order to make it work at all, the [NavMeshPlus](https://github.com/h8man/NavMeshPlus) module is used to build a navmesh based on 2D items.

Key points of setup:

* the navmesh needs to be configured following the instructions in the NavMeshPlus repo - that is, rotated around X by -90, and your tilemaps need to be split and appropriately configured to block movement.

* static obstacle sprites need to have a NavMeshObstacle component attached and should be configured to carve the navmesh.  For whatever reason, sprite collision boxes or colliders don't seem to affect the navmesh build. :(

* The actual navmesh actor also needs to be rotated around X by -90 (it'll flip itself anyway once the game starts!) and any sprites attached to the actor should be rotated around X by 90 otherwise they'll be effectively invisible (due to being edge-on to the viewer).


