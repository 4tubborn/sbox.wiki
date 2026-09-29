# APIs

Also see [[note]] for better understanding.

## Functions

These APIs are functions tags. Call them directly as needed.

Input storage is consumed by the API call and should not be relied on after the function returns.

---

### `#sbox:create`

Creates a box using storage data.

> Note:<br>
> A link will be created if Bookshelf Link Module installed. Unit boxes and interactions are children.<br>
> The absolute maximal extent is 32, the absolute minimal extent is 0.0625.

#### Inputs

**Storage `sbox:in create`:**

```json
{
  "shape": [[min_x, min_y, min_z, max_x, max_y, max_z]],
  "offset": { "x": 0, "y": 0, "z": 0 },
  "type": "collision",
  "root": true,
  "hollow": true,
  "max_step": <float>,
  "pixel": false
}
```

* `shape`: `[[min_x, min_y, min_z, max_x, max_y, max_z]]`
The list of cube coordinates (matches the format of the Bookshelf Hitbox Module).

* `offset`: `{x:<double>,y:<double>,z:<double>}` (Default: {x:0, y:0, z:0}) The positional offset of the box.

* `type`: `"collision"`|`"interaction"`|`"both"` (Default: `"collision"`)
  * *collision* creates a solid collision box.
  * *interaction* creates an interaction box.
  * *both* creates both collision and interaction boxes.

* `root`: `<bool>` (Default: `true`) Whether to spawn a new root entity for the box. If false, the executor will be the root.

* `hollow`: `<bool>` (Default: `true`) Whether to skip spawning inner shulkers.

* `max_step`: `<float>` (Default: `3.0` blocks, range: `0.0625`–`3.0` blocks) The maximum extent of each shulker collision unit.

* `pixel`: `<bool>` (Default: `false`) Whether to use pixel as unit instead of percentage of blocks, influencing `shape` `offset` `max_step`.

**Scoreboard Tags:**

Entities with the tag `sbox.init.children` will also be linked to the root entity as its children.

---

### `#sbox:create_inline {with:{}}`

Creates a box directly inline via a macro argument.

#### Inputs

**Macro Arguments (with) :**

Accepts the same fields as [[#sbox:create]].

***Example***:

```mcfunction
function #sbox:create_inline {with:{shape:[[-0.3, 0.0, -0.3, 0.3, 1.8, 0.3]]}}
```

---

> [!Caution]
> The following function tags require Bookshelf Link Module to work.

---

### `#sbox:remove`

Removes a box.

> Note: This function tag only removes unit roots, unit boxes and interactions, while other entities linked to the root entity as its children will be kept and linked.

#### Inputs

**Storage `sbox:in remove`:**

```json
{
  "keep_root": false
}
```

* `keep_root`: (Default: `false`) Whether to kill the root entity.

**Execution Context:**

* Executor: the root entity of the box.

---

### `#sbox:remove_inline {with:{}}`

Removes a box directly inline via a macro argument.

#### Inputs

**Macro Arguments (with) :**

Accepts the same fields as [[#sbox:remove]].

***Example***:

```mcfunction
function #sbox:remove_inline {with:{keep_root:true}}
```

---

### `#sbox:update_shape`

Updates the shape or the type of the box using storage data.

> Note:<br>
> Only lib-managed shape entities (unit roots, unit boxes, and interactions) are rebuilt.
> Other entities linked as children of the root are preserved.<br>
> The function tags `#sbox:init/boxes` and `#sbox:init/root` are triggered again during an update.<br>
> The flag `create.update` in the storage `sbox:re` is set to `true` when triggering those function tags.

#### Inputs

**Storage `sbox:in update`:**

Example:

```json
{
  "shape": [[min_x, min_y, min_z, max_x, max_y, max_z]],
  "offset": { "x": 0, "y": 0, "z": 0 },
  "type": "collision",
  "mode": "keep",
  "hollow": true,
  "max_step": <float>,
  "pixel": false
}
```

* `shape`: `[[min_x, min_y, min_z, max_x, max_y, max_z]]`
The list of cube coordinates (matches the format of the Bookshelf Hitbox Module).

* `offset`: `{x:<double>,y:<double>,z:<double>}` (Default: {x:0, y:0, z:0}) The positional offset of the box.

* `type`: `"collision"`|`"interaction"`|`"both"` (Default: the same type of the original box)
  * *collision* creates a solid collision box.
  * *interaction* creates an interaction box.
  * *both* creates both collision and interaction boxes.

* `mode`: `"keep"`|`"replace"` (Default: `"keep"`)
Has lower priority than `type`.
  * `keep`: Keep original type.
  * `replace`: Replace the original type. (If set to `replace`, the default type will revert to `"collision"`).

* `hollow`: `<bool>` (Default: `true`) Whether to skip spawning inner shulkers.

* `max_step`: `<float>` (Default: `3.0` blocks, range: `0.0625`–`3.0` blocks) The maximum extent of each shulker collision unit.

* `pixel`: `<bool>` (Default: `false`) Whether to use pixel as unit instead of percentage of blocks, influencing `shape` `offset` `max_step`.

---

### `#sbox:update_shape_inline {with:{}}`

Updates a box directly inline via a macro argument.

#### Inputs

**Macro Arguments (with) :**

Accepts the same fields as `#sbox:update_shape`.

---

## Debug Functions

These APIs are only designed for debugging.

---

### `debug/kill`

Kill all boxes through `kill` command.

---

> This function requires Bookshelf Link Module to work.

### `debug/remove_all`

Remove all boxes.

---

## Function Tags

These APIs are function tags. Add your functions into these tags.

---

### `#sbox:init/root`

Triggered when creating the box or updating the box. Used for initializing the root, before calling function tag [[#sbox:init/boxes]].

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The root entity (`root`: `true`) or the same as #sbox:create (`root`: `false`) |
| Dimension | The same as [[#sbox:create]] |
| Position | The same as #sbox:create |
| Rotation | The same as #sbox:create |
| Anchor | The same as #sbox:create |

---

> Note: This function tag requires Bookshelf Link Module to work.

### `#sbox:init/boxes`

Triggered when creating the box or updating the box. Used for initializing the unit roots and interactions.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The unit roots and interactions |
| Dimension | The same as [[#sbox:create]] |
| Position | The same as #sbox:create |
| Rotation | The same as #sbox:create |
| Anchor | The same as #sbox:create |

---

### `#sbox:event/on_create`

Triggered before initializing the root, unit roots and interactions (before calling the function tags [[#sbox:init/root]] and [[#sbox:init/boxes]]).

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The same as [[#sbox:create]] |
| Dimension | The same as #sbox:create |
| Position | The same as #sbox:create |
| Rotation | The same as #sbox:create |
| Anchor | The same as #sbox:create |

---

### `#sbox:event/on_remove`

Triggered before killing the box.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The root entity |
| Dimension | The same as [[#sbox:remove]] |
| Position | The same as #sbox:remove |
| Rotation | The same as #sbox:remove |
| Anchor | The same as #sbox:remove |

---

### `#sbox:event/on_update`

Triggered before updating the box and removing unit roots, unit boxes and interactions.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The root entity |
| Dimension | The same as [[#sbox:update_shape]] |
| Position | The same as #sbox:update_shape |
| Rotation | The same as #sbox:update_shape |
| Anchor | The same as #sbox:update_shape |

---

### `#sbox:event/on_left_click`

Triggered when hitting the box.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The player who hits the box |
| Dimension | The player's current dimension |
| Position | The position of the player |
| Rotation | The rotation of the player |
| Anchor | feet |

---

### `#sbox:event/on_right_click`

Triggered when interacting with the box. The box type must be `"both"` or `"interaction"`.

**Execution Context:**

| Context | Value |
| --- | --- |
| Executor | The player who interacts with the box |
| Dimension | The player's current dimension |
| Position | The position of the player |
| Rotation | The rotation of the player |
| Anchor | feet |

---

## Predicates

These APIs are predicates. Call them directly as needed.

### `sbox:children`

Check whether the entity is a unit root or an interaction.

### `sbox:interaction`

Check whether the entity is an interaction.

### `sbox:unit_root`

Check whether the entity is a unit root (text display).

### `sbox:unit_box`

Check whether the entity is a unit box (shulker).
