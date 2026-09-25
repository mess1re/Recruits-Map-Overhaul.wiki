# Collision API

Axiomata can use model parts for collision instead of one entity bounding box.

## Structure contract

Implement `CollidableStructure` on the owning entity.

| Method | Contract |
| --- | --- |
| `collisionGroups()` | All model groups used for picking and collision queries |
| `solidCollisionGroups()` | Subset that blocks movement; defaults to all groups |
| `collisionTransform()` | Current world position and yaw |
| `previousCollisionTransform()` | Previous-tick position and yaw |
| `previousCollisionGroups()` | Previous pose for animated groups |
| `previousSolidCollisionGroups()` | Previous solid pose |
| `climbableGroups()` | Optional non-solid climbable regions |

Use `CollisionGroup.fixed` for static groups. Use `CollisionPose` for synchronized translations or rotations of moving model parts. GeckoLib client-only animation state must not drive server collision.

## Runtime systems

| API | Use |
| --- | --- |
| `StructureCollisionSystem` | Registration, nearby lookup and entity movement collision |
| `StructureMotionSystem.tickStructure` | Register a structure and carry/push entities when it moves |
| `StructureCollisionResolver` | Sweeps, support tests, bounds, point/segment queries |
| `StructureInteractionPicker` | Target model parts instead of the entity bounding box |
| `StructureClimbingSystem` | Climbable model regions and guided climbing state |
| `StructurePathfindingSystem.blocked` | Mark solid geometry as blocked for path evaluators |

Call `StructureMotionSystem.tickStructure(this)` once per structure tick when moving geometry must carry nearby entities. Otherwise register and unregister through `StructureCollisionSystem` with the entity lifecycle.

Vanilla pathfinding works automatically. Custom path evaluators must call `StructurePathfindingSystem.blocked(mob, x, y, z)` from their node test.

## Model geometry

`CollisionShape` stores the parts of one model bone in local space. `CollisionGroup` combines the shape with its current pose. The content mod must export these shapes; Axiomata does not read collision from the rendered model at runtime.

Local axes are:

- positive X: right;
- positive Y: up;
- positive Z: structure forward.

For moving groups, current and previous lists must use stable group names so Axiomata can match poses across ticks.
