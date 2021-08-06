# What are Tasks?

Test

| #          | Character                 | Dialogue                                                                          | Notes          |
|---------------|--------------------------|--------------------------------------------------------------------------------------|------------
| 0000        | Pilot     | Sigma Alpha 2, heading due south over the city. We're on route, everything's a go.         |          |
| motionwk      | EntityData2/DataPtr2     | Stores values such as speed, acceleration, friction, angular velocity etc.           |          |
| forcewk       | ObjUnknownA/UnknownA_ptr | Stores a callback function pointer, angular velocity and X/Y/Z speed.                |          |
| anywk         | ObjUnknownB/UnknownB_ptr | A general purpose worker that stores 16 bytes of data.                               |          |
| bosswk        | EntityData1/DataPtr1     | Used by bosses, can store X/Y/Z speed/acceleration and vertex welding data.          |          |
| playerwk      | CharObjData2/DataPtr2    | Stores various parameters used by playable characters.                               |          |
| chaoswk       |                          | Stores camera and collision-related data, a texture list, a boss worker, timers etc. |          |
| colliwk       | CollisionInfo            | Stores additional collision data if the object uses shape (CCL) based collision.     |          |
| eventwk       |                          | Stores face morph data, shadow size and other data for characters and cutscenes.     |          |
| shadowwk      |                          | Stores position, rotation and size for character shadow.                             |          |

Some workers can store pointers to workers of other types. There are also unique workers for some specific things - for example, Egg Hornet's jet fumes have a dedicated worker that stores texture animation data and current animation frame, Egg Viper has its own worker, Adventure Field NPCs have their workers per level etc. However, the most commonly used worker is `taskwk`. The structure is set up as follows:
```
