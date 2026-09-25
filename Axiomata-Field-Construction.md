# Field Construction

## Placement

The preview matches the finished result's size and rotation.

### Ground

- The targeted support block must have a sturdy top face.
- Sturdy blocks must support at least 40% of the result footprint.
- The entity bounds must be free of world collision and other unfinished machines.

### Water

- The target and sampled points under the result footprint must contain water.
- The entity bounds must be free of collision and other unfinished machines.
- The blueprint must specify `preview_entity`.

Starting construction places the unfinished result directly.

## Stage work

Stages follow the order in the blueprint JSON.

- Only the current `section` accepts hammer hits.
- The first valid hit takes all materials for that stage.
- Later hits advance work without consuming the same kit again.
- Completing a stage reveals the next section; completing the last stage marks the result finished.
- Creative builders neither consume nor receive materials.

Work per stage is:

```text
base hits = clamp(ceil(allocated items × hitsPerItem), minStageHits, maxStageHits)
final hits = clamp(round(base hits × quality multiplier), minStageHits, maxStageHits)
```

An explicit positive `hits` value replaces the first calculation, but quality and clamping still apply.

## Dismantling unfinished results

Sneak-right-click with the construction hammer.

1. If the current stage has partial work, that work is cancelled and its committed materials are returned.
2. Otherwise the last completed stage is removed and its materials are returned.
3. If nothing has been built, the unfinished entity is removed.

After construction, repair and dismantling are handled by the mod that added the result.
