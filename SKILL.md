[SKILL.md](https://github.com/user-attachments/files/35660753/SKILL.md)---
name: "neverlose-lua-api"
description: "Write, review or debug Neverlose (CS2) Lua scripts: events, ui, render, entity, trace, cmd, insecure memory/ffi/hooks, plus the newer PascalCase API spec and its implementation status."
---

# Neverlose Lua API (betav3 3.7.5.42)

Source: github.com/PbLJk/neverlose-lua-api (docs/legacy-api.md, docs/compatibility.md, docs/new-api/**).

There are TWO APIs. Always know which one you're writing against.

| API | Style | Status in this build |
|---|---|---|
| **Legacy API** (sections 1–15 below) | lowercase, `events.on`, `ui.tab`, `render.rect`, `vector()`, `color()` | **Implemented.** Default choice. |
| **New math types** (`Vector`, `QAngle`, `Vector2D`, `Color`, `mathlib`, …) | PascalCase FFI cdata | Ported (15 modules, 461 checks). **Only installed when Allow Insecure is on.** |
| New non-mutating queries: `ui.GetAlpha`, `ui.GetPosition`, `ui.GetSize`, `ui.GetCursorPosition`, `engine.GetScreenSize`, `engine.GetViewAngles` | PascalCase | Ported. |
| New UI constructors (`ui.AddTab`, `AddToggle`…), control overrides, callbacks | PascalCase | **Not ported.** |
| All other new namespaces (`events.x:Set`, `render.Draw*`, `entity.Lookup*`, `trace.Ray`, `UserCmd`, `http.Get`, `websocket`, `nav`, `motion`, …) | PascalCase | **Reference only — not verified as implemented.** |
| New ragebot/menu/skinchanger/grenade core | — | Not ported. |

Rules:
- Write scripts in the legacy API unless the user explicitly targets the new spec (e.g. official Neverlose CS2 build). If you use new-API calls, say they may not exist in betav3.
- New FFI values (`Vector`, `Color`) are **not** accepted by legacy native functions; legacy functions need `vector()` / `color()` tables. Don't mix them.
- No example in the repo has been validated in-game; recovered signatures marked `(?)` are uncertain.

---

## 0. Environment & sandbox

- Runtime: **LuaJIT 2.1 / Lua 5.1**. Internal userdata types are named `wl.*` (`wl.entity`, `wl.ui`, `wl.cmd`…).
- Std libs: base, `table`, `string`, `math`, `bit`, `jit`. `ffi` **only with Allow Insecure**.
- `io`, `debug`, `package` absent. `dofile`/`loadfile` are `nil`. `load`/`loadstring`/`require` are custom (`require` caches in `REGISTRY.wl_modules`).
- `os` trimmed to `os.clock()` (= `globals.realtime`), `os.time()`, `os.date()`.
- `print(...)` → Lua output via `tostring`.
- Script install: drop `.lua` into `C:\neverwin\scripts`, refresh Extensions, load. Header convention: `-- @author Name` / `-- @uid 1`.
- Folders: `scripts\images\` (load_image/load_svg), `scripts\fonts` + `Windows\Fonts` (render.font), `scripts\particles` (particle.override), `scripts\data` (file.*), `scripts\data\db\<name>.json` (db.*).

**Context restrictions (common source of errors):**
- `render.*` drawing → only inside `paint` (error: "render.* draws only inside a paint callback").
- `trace.*`, `engine.simulate` → only in `createmove`, `frame_stage`, game-event callbacks (except `trace.scale_damage`, `trace.smoke`).
- `wl.cmd` valid only inside its `createmove`; `wl.view` only inside `override_view`; `wl.event` only inside its callback. Don't store them.

---

## 1. events

```lua
id = events.on(name, fn) -> integer
ok = events.off(id) -> boolean
```

| Event | Callback args |
|---|---|
| `paint` | — |
| `createmove` | `cmd: wl.cmd` |
| `frame_stage` | `stage: integer` (`stage.*`) |
| `override_view` | `view: wl.view` |
| `menu_toggled` | `open: boolean` |
| `level_init` | `map: string` |
| `level_shutdown` | — |
| `movement_hit` | `string, number, number` (meaning unknown) |
| `player_esp` | `player: wl.entity, box: {left, top, right, bottom}` |
| `unload` | — |
| any game event (`player_hurt`, `player_death`, …) | `ev: wl.event` |

## 2. Prelude types (Lua tables)

### `vector(x?, y?, z?)` — `{x,y,z}`, default 0
Operators: `+ - * /` (vector or number, component-wise), unary `-`, `==`, `tostring`.
Methods: `length()`, `length_sqr()`, `length2d()`, `dist(o)`, `dist2d(o)`, `dot(o)`, `cross(o)`, `normalized()`, `clone()`, `unpack()`, `is_zero()`, `lerp(o,t)`, `forward()` (angles→direction), `angle_vectors()` → forward, right, up, `angles()` (direction → `vector(pitch, yaw, 0)`).

### `color(r?, g?, b?, a?)` / `color("#RRGGBB[AA]")` — `{r,g,b,a}` 0..255, default 255
`color(v)` = grey `(v,v,v)`. Methods: `alpha(a)` (copy), `lerp(o,t)`, `unpack()`, `hex()` → `"rrggbbaa"`, `hsv()` → h,s,v (0..1), `darken(f=0.5)`, `lighten(f=0.5)`, `gray()`.
Also `color_hsv(h, s, v, a?)` (h 0..1) and `color_percent(p, a?)` (red→green).
Native functions read `r,g,b,a` fields (clamped); a non-table errors "a color is needed: color(r, g, b, a)".

### math extensions
`math.clamp(v,lo,hi)`, `math.lerp(a,b,t)`, `math.round(v)`, `math.remap(v,a,b,c,d)`, `math.normalize_angle(a)` (→ -180..180), `math.calc_angle(from,to)` (= `(to-from):angles()`).

### json
`json.encode(v) -> string` (max depth 200; NaN/inf → null), `json.decode(text) -> value | nil, err`, `json.null`.

### db
`db.save(name, value) -> boolean` (json to `data\db\<name>.json`), `db.load(name, default) -> value`. Name: letters, digits, `_`, `-` only.

## 3. entity

```lua
entity.local_pawn() -> wl.entity|nil
entity.local_controller() -> wl.entity|nil
entity.get(index) -> wl.entity|nil
entity.from_handle(h) -> wl.entity|nil
entity.from_address(addr) -> wl.entity
entity.players() -> { {controller=wl.entity, pawn=wl.entity|nil}, ... }
entity.all(class_name?) -> { wl.entity, ... }
```

`wl.entity` methods:
| Method | Returns |
|---|---|
| `address()` / `class_name()` / `name()` | number / string / string |
| `health()` `armor()` `team()` `flags()` | integer (`flags` = `m_fFlags`) |
| `alive()` `is_enemy()` `is_local()` `on_ground()` `scoped()` | boolean |
| `origin()` `velocity()` `eye_position()` `eye_angles()` `aim_punch()` | vector |
| `bone(i)` / `hitbox(i)` | vector\|nil (hitbox = center) |
| `hitboxes()` | `{ {index, group, group_name, radius, bone, shape, translation_only, center, mins, maxs}, ... }` |
| `pawn()` | controller → pawn |
| `weapon()` / `weapons()` | active weapon / `{wl.entity}` (`m_hMyWeapons`) |
| `weapon_info()` | `{def, name, display, type, gun, clip, reserve, max_clip, max_speed, full_auto, can_shoot, inaccuracy, spread, ...}`\|nil |
| `steam_id()` | string (`%llu`)\|nil |
| `ping()` / `money()` | integer\|nil |
| `observer_target()` | wl.entity\|nil |
| `bbox()` | left, top, right, bottom (screen)\|nil |
| `avatar(size?)` | wl.texture (1..512) |
| `get(class, field, type)` / `get(offset, type)` | schema/offset read |
| `set(class, field, type, value)` / `set(offset, type, value)` | write — **insecure** |
| `vdata(field, type, class="CCSWeaponBaseVData")` (?) | value |
| `==`, `tostring` → `"entity(<class>: <ptr>)"` | |

Types for `get`/`set`/`memory.*`: `int uint short byte int64 float double bool ptr vector handle string` (string read-only). Missing field: "schema: no field %s::%s".

## 4. render (draw calls only in `paint`)

```lua
render.rect(x, y, w, h, color, rounding?, thickness?, corners?)   -- corners: int or string
render.rect_filled(x, y, w, h, color, rounding?, corners?)
render.rect_filled_multicolor(x, y, w, h, c1, c2, c3, c4)
render.gradient(x, y, w, h, c1, c2, horizontal?)
render.line(x1, y1, x2, y2, color, thickness?)
render.circle(x, y, r, color, segments?, thickness?)
render.circle_filled(x, y, r, color, segments?)
render.circle_gradient(x, y, r, inner, outer, segments?)
render.triangle_filled(x1,y1, x2,y2, x3,y3, color)
render.triangle_multicolor(x1,y1,c1, x2,y2,c2, x3,y3,c3)
render.poly(points {{x,y},...}, color, thickness?, closed?)
render.poly_filled(points, color)
render.pie(x, y, r, fraction, color, segments?, start?)         -- (?)
render.arc(x, y, r, start_deg, end_deg, color, thickness?, segments?)
render.shadow(x, y, w, h, color, thickness?, rounding?)
render.blur(x, y, w, h, strength?, tint?) -> boolean
render.text(x, y, color, text, flags?, size?, font?)
render.image(texture, x, y, w?, h?, color?, rounding?)
render.clip_push(x, y, w, h, intersect?) ; render.clip_pop()
```
Callable anywhere:
```lua
render.text_size(text, flags?, size?, font?) -> w, h
render.wrap_text(text, max_width, size?, font?) -> {line,...}
render.world_to_screen(v: vector) -> x, y | nil
render.screen_size() -> w, h
render.scale() -> number            -- DPI fraction
render.menu_scale() -> number
render.theme(name?) -> color | {[name]=color}
render.font(name, size?) -> wl.font                 -- wl.font:loaded()
render.load_image(file, w, h) -> wl.texture | nil, err   -- 1..4096
render.load_svg(file, height) -> wl.texture | nil, err
render.texture(rgba, w, h) -> wl.texture            -- #rgba == 4*w*h, 1..2048
render.icon(name, height?) -> wl.texture | nil, "no such icon"
render.icons() -> {name,...}
```
Max 256 textures per script. `wl.texture:size()` → w, h. Create fonts/textures once at load, not per frame.

## 5. trace (createmove / frame_stage / game events)

```lua
trace.line(from, to, opts?) -> result
trace.hull(from, to, mins, maxs, opts?) -> result
-- opts: wl.entity (skip) | {skip = ent|{ent,...}, mask, layer, type, mins, maxs}
-- result: {hit, fraction, position, normal, entity|nil, start_solid, friction, ...}
trace.bullet(from, to, target?, hitgroup?) -> {hit, entity, damage, penetrated, position, range, target_damage, target_hit}
trace.damage(target, pos, hitgroup?, from?) -> number
trace.can_penetrate(from, to) -> boolean
trace.scale_damage(damage, hitgroup, target) -> number   -- any context
trace.smoke(from, to) -> boolean, number                 -- any context
```
`trace.mask`: `visible = 1847299`, `shot = 1847307`, `player = 1839107`.

## 6. ui (menu)

Constructors work with `.` or `:` (`ui.checkbox(...)` == `tab:checkbox(...)`); a leading table arg is dropped.
```lua
tab   = ui.tab(name, icon?)            -- max 64 tabs/script
group = tab:group(name)                -- tab & group expose all constructors
ui.sidebar(name?, icon?)
ui.checkbox(name, default?)
ui.slider_int(name, min, max, default?, fmt="%d")
ui.slider_float(name, min, max, default?, fmt="%.2f")
ui.combo(name, items, default_index?)
ui.multi_combo(name, items, defaults?)       -- defaults: {bool|int}
ui.listbox(name, items, default?, height?)
ui.color(name, default?: color, alpha?)
ui.button(name, callback?)
ui.text(name, default?)                       -- text input
ui.label(text) ; ui.divider(text?)
ui.keybind(name, key?)
ui.image(name, texture, height?)
ui.custom(name, height, fn(x, y, w, h, input))
ui.widget(name, w, h, fn(x, y, w, h, input))
-- input: {hover, click, rclick, mx, my, hovered, active, down, clicked, released,
--         right_down, right_clicked, dragging, x, y, wheel}
ui.find(page, group, ...name) -> wl.menu_control | group   -- built-in menu items
ui.binds(active_only?) -> { {name, mode, value, reference, is_active}, ... }
ui.beta_exploits(enable?) -> boolean
ui.alpha() ; ui.scale(name_or_value, ...) ; ui.position()/ui.size()/ui.cursor() -> vector
ui.style(key?) ; ui.localize(lang, key, text) ; ui.units(value?)  -- "metric"/"imperial"
```
All return `wl.ui`.

`wl.ui` (script-owned): `get(index?)` (bool/int/number/string/`{[item]=bool}`/color), `set(value, ...)`, `visible(bool?)`, `depends(other, value?)`→self, `callback(fn)`→self, `items(list)` (combo/listbox), `active()` (keybind), `name()`, `tooltip(text?)`→self, `inactive(bool, reason?)`→self, `image(texture)`→self, `position()`→x,y, `set_position(x,y)`→self.

`wl.menu_control` (from `ui.find`): `get`, `get_value`/`set_value`, `get_raw_value`/`set_raw_value`, `get_values`/`set_values`/`get_raw_values`/`set_raw_values`/`get_effective_values` (multi-select), `get_default`/`set_default`, `get_name`, `get_visible`/`set_visible`, `get_disabled`/`set_disabled`, `get_tooltip`, `get_icon`, `get_id`, `get_type` (`toggle|slider|combo|multicombo|unknown`), `get_is_down`, `get_parent`, `get_items`, `get_min`/`set_min`, `get_max`/`set_max`, `export()`→JSON, `group()`, `add_callback(fn)`/`remove_callback(fn)`.
These exist but always throw on built-ins ("script does not own this element" etc.): `set_name`, `set_icon`, `import`, `color_picker`, `color_set`, `color_modes`, `set_tooltip`, `set_items`, `get_category`, `set_category`, `get_categories`, `chip`.

## 7. engine, globals, input, game

```lua
engine.exec(cmd) ; engine.in_game() ; engine.screen_size() -> w, h
engine.play_sound(name)                 -- panorama $.PlaySoundEvent
engine.view_angles() -> vector ; engine.set_view_angles(v) -> boolean
engine.camera_angles() -> vector ; engine.max_speed() -> number
engine.post_state() -> {valid, status, flags, on_ground, move_type, landed_frac, landed, tick, origin, velocity, ...}
engine.simulate(ticks, fn?) -> { {valid, flags, on_ground, move_type, jumped, landed, landed_frac, duck, origin, velocity}, ... }  -- createmove only

globals.curtime() / realtime() / frametime() ; globals.interval() -> 0.015625
globals.tickcount() / framecount()

input.key_down(vk) ; input.key_pressed(vk) ; input.key_name(vk) -> string|nil
input.cursor() -> x, y ; input.menu_open() -> boolean

game.map() ; game.in_menu() / warmup() / freeze_time() / bomb_planted() / match_started()
game.rounds_played() ; game.round_time_left()
```
Note: legacy `globals.*` are **functions**; in the new spec they are fields.

## 8. client, user, log, config, binds, cvar, schema, panorama

```lua
client.delay(seconds, fn) ; client.unload() ; client.reload()
client.name() ; client.insecure() -> boolean ; client.notify(text, title?)
client.owner() -> {name, uid, mine, since, loaded_by, loaded_uid}
user.name() ; user.uid() ; user.info() -> {name, uid} ; user.avatar(size?) -> wl.texture
log.chat(...) ; log.console(...)        -- prefixed "[script] "
config.get(path) ; config.set(path, value) -> boolean ; config.keys(prefix?) -> {path,...}
binds.list() -> { {field, key, key_name, mode, value, number, active}, ... }
binds.add(field, key, mode?: "hold"|"toggle"|"always", value?) ; binds.remove(field, key?) ; binds.active(field, key?)
cvar.find(name) -> wl.cvar|nil          -- get_int/get_float/get_bool, set_int/set_float/set_bool, restore(), name()
schema.offset(class, field) -> integer
panorama.run(js, context?: "hud"|"menu")
```

## 9. wl.cmd (createmove arg)

`number()`, `tick()`, `buttons()`/`set_buttons(mask)`, `has(btn)`/`press(btn)`/`release(btn)`, `move()`→forward, side / `set_move(forward, side, ?bool)`, `upmove()`/`set_upmove(v)`, `view_angles()`→vector / `set_view_angles(v)` / `lock_angles()`, `rotate_movement(yaw, ?bool)`, `mouse_delta()`→dx, dy, `predicted()`, `subticks()`→`{ {index, when, button, pressed, forward, left, pitch, yaw, is_button}, ... }`, `add_subtick({when, button, pressed, yaw, left, forward})`→bool, `clear_subticks()`, `add_button(btn, when?, pressed?)`→bool, `remove_button(btn)`.

`buttons.*` (alias `button.*`): `attack=1, jump=2, duck=4, forward=8, back=16, use=32, left=512, right=1024, attack2=2048, reload=8192, speed=65536` (`button.sprint=65536`, `button.score=8589934592`).
`stage.*`: `lagcomp=6, net_update_end=7, render_start=12`.

## 10–14. view, event, particle, esp, utils

- `wl.view` (override_view): `fov()`/`set_fov(v)`, `viewmodel_fov()`/`set_viewmodel_fov(v)`, `origin()`/`set_origin(v)`, `angles()`/`set_angles(v)`, `aspect()`.
- `wl.event` (game events): `name()`, `get_int(k)`, `get_float(k)`, `get_bool(k)`, `get_string(k)`, `get_controller(k)`→wl.entity, `get_pawn(k)`→wl.entity.
- `particle.create(name, attach?)`→wl.particle ; `particle.precache(name)` ; `particle.override(game_path.vpcf, file)` → true | nil, err. `particle.attach.{absorigin=0, absorigin_follow=1, customorigin=2, customorigin_follow=3, point=4, point_follow=5, eyes_follow=6, overhead_follow=7, worldorigin=8, rootbone_follow=9}`. `wl.particle` (chainable): `set_point(cp, vector|x,y,z)`, `set_color(cp, color)`, `bind(cp, entity, attach?, attachment?)`, `path({vector,...})` (≥2), `lifetime(s)`, `destroy()`, `valid()`, `index()`. cp 0..63.
- `esp.add_text|add_bar|add_icon(name, fn, opts?)`→wl.esp_element; opts `{side="top"|"bottom"|"left"|"right", color, second, size, small, text}`; `fn(entity, bool, entity|nil)` → element value (args uncertain). `esp.remove(name)`. Element: `remove()`, `settings(target="enemy"|"team"|"local")` → `{enabled, side, color, second, size, text}`.
- `utils.base64_encode/decode(s)`, `fnv1a(s)`, `murmur2(s, seed?)`, `time()`, `date(fmt="%Y-%m-%d %H:%M:%S", time?)`, `clipboard_get()`/`clipboard_set(s)` (**insecure**).

## 15. Insecure API (Allow Insecure only — check `client.insecure()`)

```lua
memory.read(type, addr) ; memory.write(type, addr, value)
memory.find_pattern(module, "48 8B ? ?") -> addr|nil
memory.module(name) -> base, size ; memory.export(module, name) ; memory.interface(module, name)  -- CreateInterface

file.read(name) -> string | nil, "cannot open" ; file.write/append(name, data) -> bool
file.exists(name) ; file.remove(name) ; file.list(dir?)       -- root scripts\data

http.get(url, opts?, cb) ; http.post(url, body, opts?, cb)
-- opts {headers={[k]=v}, timeout=s}; returns true | false, "too many requests running"
-- cb(res): {ok, status, body, error, headers}

hook, original = hooks.add(target, "ctype", fn)   -- ffi.cast wrapper, keeps callback alive; max 64
hook = hooks.add(target, callback_address)
hooks.remove(hook) ; hooks.list()                 -- wl.hook: original(), target(), active(), remove()
```
`ffi` = stock LuaJIT FFI.

---

## Legacy script template

```lua
-- @author you
-- @uid 1
local tab   = ui.tab("My Script")
local group = tab:group("Settings")
local enabled = group:checkbox("Enabled", true)
local accent  = group:color("Accent", color(150, 200, 255))
local size    = group:slider_int("Size", 8, 32, 14):depends(enabled)
local font    = render.font("verdana.ttf", 14)

events.on("paint", function()
    if not enabled:get() then return end
    local pawn = entity.local_pawn()
    if not pawn or not pawn:alive() then return end
    local sw, sh = render.screen_size()
    render.rect_filled(20, 80, 190, 35, color(15, 18, 25, 210), 6)
    render.text(30, 90, accent:get(), ("HP %d"):format(pawn:health()), nil, size:get(), font)
end)

events.on("createmove", function(cmd)
    if cmd:has(buttons.jump) and not entity.local_pawn():on_ground() then
        cmd:release(buttons.jump)
    end
end)

events.on("player_death", function(ev)
    local victim = ev:get_pawn("userid")
    if victim then log.console("died:", victim:name()) end
end)

events.on("unload", function() print("bye") end)
```

---

# New API spec (PascalCase) — condensed reference

Remember: outside the math types and the six ported queries, treat everything here as **unverified in betav3**.

## Extra base globals
`defer(fn, ...)` (cleanup on unload), `traceback(msg?)` (xpcall handler), `perf()` → ScriptPerformance, `printf(fmt, ...)`, `toticks(sec)` / `totime(ticks)` (64 tick), `inext`, `rawlen`. `require("table.new")`, `require("table.clear")`.

## Math value types (ported; need Allow Insecure)
FFI cdata with operators. Static-style calls also work as methods (`QAngle.GetForward(a)` == `a:GetForward()`).
- **Vector(x?,y?,z?)** / `Vector(other)`. Source 2 axes: x forward, y left, z up. Ops `+ - * /`, unary `-`, `#v` = length, `==`. Constants `vZero vOne vForward vLeft vUp vInvalid`. Methods: Length, LengthSqr, Length2D, Length2DSqr, DistTo, DistToSqr, DistTo2D, DistTo2DSqr, Dot, Cross, Normalized, NormalizedSafe, NormalizeInPlace(Safe), Lerp, InverseLerp, Scale(d), MulAdd, Min, Max, Negate, Zero, IsZero, EqualsZero, IsValid, Invalidate, IsReasonable, ToAngle, To, Flatten, ProjectOnto, ClosestLinePoint, RayDist, IsIntersect, AsVector2D, Get2DDirection, GetVectorDirection2D, To2DDirection, GetLeftVectors, GetRightVectors, FLU, InitFLU, OffsetX/Y/Z, Largest/SmallestComponent(Value), IsLengthGreater/LessThan, Unpack, Copy, Init.
- **QAngle(pitch?,yaw?,roll?)** (positive pitch looks down). Ops `+ - * /`, unary `-`. `vZero vInvalid`. Methods: Pitch, Yaw, Roll, Init, Normalize (also `QAngle.Normalize(number)`), Normalized, NormalizePositive, Clamp, GetForward, GetLeftVectors, GetRightVectors(+Transpose), RotateVector, ToMatrix, ToQuaternion(Storage), Length(Sqr), Negate, IsValid, Invalidate, IsEqual(o, tol), Unpack, Copy.
- **Vector2D(x?,y?)**: Length(Sqr), DistTo(Sqr), Dot, Cross, Normalized(Safe), NormalizeInPlace(Safe), Lerp, Scale(d), MulAdd, Min, Max, Negate, Zero, IsZero, IsValid, AsVector, To2DDirection, Unpack, Copy, Init.
- **Color(r?,g?,b?,a?)** bytes 0..255: Unpack, Lerp(a,b,t), Hex.
- **Vector4D**, **VectorAligned** (16-byte, has `w`; 2D/4D variants of Length/Normalize/IsZero), **RadianEuler / DegreeEuler / RotationVector**, **Quaternion / QuaternionStorage** (x,y,z imaginary, w real; FromAxisAngle, FromQAngle, Normalize(d), Conjugate, Inverse, RotateVector(ByInverse), RotateAABB, GetForward/Left/Up, GetAxisAngle, ToMatrix, ToQAngle, To*Euler), **matrix3x4_t / matrix3x4a_t** (Init*, GetOrigin/SetOrigin, GetColumn/Row, GetForward/Left/Up, TransformVector(ByInverse), RotateVector, TransformAABB, InverseTR, Transposed, ToQuaternion/ToQAngle/ToCTransform), **CTransform / CTransformUnaligned** (position + quaternion + uniform scale; InitFromQAngles/Quaternion/Matrix, Get/SetOrigin, Get/SetOrientation, SetAngles, TransformVector, RotateVector, ToMatrix), **VMatrix** (4x4; V3Mul, V4Mul, MatrixMul, InverseGeneral, InverseTR, Transpose, Get/SetTranslation, basis getters/setters), **VPlane / Frustum_t** (DistTo, GetPointSide, BoxOnPlaneSide, CullPoint, CullBox, IntersectLineSegment, ReflectPoint, InitFromPointAndNormal), **AABB_t** (mins/maxs; GetCenter, GetSize, AddPointToBounds, Expand, Overlaps, ContainsPoint, ClosestPoint, DistanceTo), **Rect_t** (int x,y,w,h; Intersects, Contains, ContainsPoint, Union).
- **mathlib.*** (~190 funcs, Source-SDK names): angles (AngleNormalize, AngleNormalizePositive, AngleDiff, InterpolateAngles, QAngleFromForwardVector, UTIL_VecToYaw), interpolation (Lerp(percent,a,b), VectorLerp, Approach, SmoothDamp, RemapVal(Clamped), SimpleSpline, Bias, Gain, Clamp, Snap, Sign), quaternions (AngleQuaternion, AxisAngleQuaternion, QuaternionSlerp/Blend/Mult/Diff/LookAt, ShortestArc), matrices (AngleMatrix, MatrixAngles, QuaternionMatrix, ConcatTransforms, MatrixInvert, SetupMatrix*, MatrixBuildPerspective), geometry (CalcClosestPointOnLineSegment, PointWithinViewAngle, PlaneIntersection, CalcDistanceToAABB, ClosestPointOnAABB, BoundsFromPointList, TransformAABB, BezierEvaluate/Tangent, FrustumPlanesFromMatrix), comparisons (AlmostEqual, FloatsAreEqual, CloseEnough, MatricesAreEqual).

## Events (spec)
`events.<name>:Set(fn)`, `:Unset(fn)` (same function reference), `:Fire(...)` (custom events between scripts). Misspelled names silently never fire.
- Cheat events: `render`, `createmove(cmd: UserCmd, player: simulation.Player)`, `pre_movement`, `post_movement` (same args), `override_view(view.ViewContext)`, `override_viewmodel(view.ViewmodelContext)`, `post_update_viewmodel(arms, weapon)`, `input_poll(input.InputPollContext)`, `mouse_input(m) -> boolean?`, `console_input(text) -> false?` (false blocks), `execute_client_cmd(text) -> false|string`, `entity_created(_early)`, `entity_deleted`, `entity_networked`, `post_data_update`, `level_init`, `ready_for_match`, `shutdown(reason)`, `config_state(state)`, `display_mode_changed(mode)`, `aim_fire(shot: ragebot.Shot)`, `aim_ack(shot)`, `usermsg_say_text`, `usermsg_report_hit`, `usermsg_vote_*`, `usermsg_call_vote_failed`.
- Game events: engine names (player_death, player_hurt, round_start, bomb_planted, weapon_fire, bullet_impact, item_purchase, …). Callback gets one table; player fields like `userid` hold the entity (or nil), `userid_raw` the raw value.

## Namespaces (spec signatures)
- **render** (only in `render` event; positions are `Vector2D`, colors `Color`): DrawLine, DrawBezier, DrawRect, DrawRectOutline, DrawRectShadow, DrawRectGradient(tl,tr,bl,br), DrawRectGlow, DrawWindow, DrawCircle(center, color, r, start_deg?, pct?), DrawCircleOutline, DrawCircleGradient, DrawCircleBlur, DrawCircleShadow, DrawEllipse(*), DrawTriangle(Outline), DrawPoly, DrawPolyline, DrawPolyGradient, DrawPolyShadow, DrawImage(image, pos, size?, color?, mode?, rounding?), LoadImage(bytes, size?), LoadImageRGBA, LoadImageFromFile, CreateShader(hlsl, cb?)/DrawShader, LoadFont(render.EspFont.kRegular | name, size, effect?, hinting?), DrawText(pos, color, font, flags?, ...), DrawTextEx(pos, color, font, size, flags?, ...), MeasureText(Ex), Push/Pop: Smoothing, Blur, ClipRect, Shadow, ClipShader(Rect/Circle), ComplexShadow, Rotation, Transform.
- **ui**: `ui.AddTab(name):AddGroup(name, column?)` → `AddToggle, AddSlider(name,min,max,default?,scale?,fmt?), AddCombo, AddMultiCombo, AddList, AddMultiList, AddTextBox, AddLabel, AddButton, AddHotkey, AddColorPicker, AddColorSet, AddColorModes, AddImage, Entity`. `ui.Variable`: `.value`, `.raw_value`, `.default`, `.items`, `.min/.max`, `.visible`, `.disabled`, `.tooltip`; `Get/GetValue/SetValue`, `AddCallback(fn, call_now?)`, `RemoveCallback`, `Chip`, `AddGroup`, `AddColorPicker`. Also `ui.Lookup(root, ...)`, `GetAlpha`*, `GetPosition`*, `GetSize`*, `GetCursorPosition`*, `GetScale`, `Scaled`, `GetStyleColor`, `GetActiveBinds`, `SetSidebarEntry`, `Localize`, `GetUnitSystem`, `ConvertDistance`. (* = ported)
- **entity**: GetLocalPlayer() → controller, pawn; GetLocalPlayerPawn/Controller, GetViewPawn, GetObservedPawn, LookupByIndex/ByHandle, LookupPlayerControllerBySlot/ByUserId, ListByClassName, IterateByClassName, FirstByClassName, *ByDesignerName, Iterate, IteratePlayers(enemies_only?, include_dead?), GetPlayerPawns, GetPlayerControllers, GetGameRules, GetPlayerResource, GetWeaponDataByClassName. Entity methods: GetField/SetField(schema name), GetAbsOrigin/SetAbsOrigin, GetAbsAngles, GetAbsVelocity, GetHealth, GetMaxHealth, IsAlive, IsDormant, IsEnemy, IsValid, EntIndex, GetDesignerName, GetHitbox(Position), GetBoundingBox, UpdateBones, GetSkeleton; pawn: GetActiveWeapon, GetMyWeapons, GetEyePosition, GetEyeAngles, GetPlayerController, ScaleDamage, GetBombDamage, GetPlayerSimulation; controller: GetPawn, GetPlayerPawn, GetPlayerSlot, GetPlayerUserId, GetPlayerName, GetPlayerAvatar; weapon: GetWeaponData, GetInaccuracy, GetSpread; SetGlowColor. `Hitbox`: GetOrigin, GetCenter, GetCapsule, GetTransform.
- **trace**: `trace.Filter(ignore?, interacts_with?, collision_group?, object_set?)` or table; Ray, Sphere, Capsule, AABB, ConvexHull, Bullet(start, end, attacker, vdata?, filter?), IntersectSphere/Capsule. Result `trace.Trace`: fraction, endpos, hitpos, normal, enthit, hitbox, startsolid, contents, surface, damage. Enums CONTENTS, MASK, collision groups.
- **UserCmd** (spec createmove): fields `viewangles`, `forwardmove`, `leftmove`, `upmove`, `in_attack`, `in_jump`, `in_duck`, `in_*` (InButtonHandle: down/pressed/released/state), `mousedx/dy`, `random_seed`, `client_tick`, `weaponselect`, `subtick_moves` (EmplaceBack/Remove/Clear/Size), `input_history`; `Clone()`, `Finalized(sim)`. **simulation**: Player (RunCommand, Clone, GetEyePosition, IsEnemy, GetSimpleFilter, `.movement`, `.weapon`), Movement (CanMove, CanJump, GetMaxSpeed), Weapon (IsPrimaryAttackReady, GetInaccuracy, GetSpread, IsGun, IsKnife), `simulation.Grenade(src, thrower?)` → SetThrow, Run, GetPath, GetBounces, GetDamage.
- **globals** (fields): curtime, realtime, frametime, absoluteframetime, tickcount, tickinterval, framecount, maxplayers, in_simulation, interpolation_amount.
- **engine**: GetScreenSize()*, GetViewAngles()*, GetLevelName(Short), GetClientTick, GetServerTick, GetDisplayMode.
- **input**: `input.buttons.<name>` (down, pressed, released, binding, *_tick), `input.analog.<name>`, `input.poll_tick`; InputPollContext (Get/SetViewAngles, shoot_position, in_*).
- **console**: `console.<name>` → Variable (`.value`, `.default`, `.min/.max`, `.type`) / Command (callable) / CommandLine; `console.Execute(...)`.
- **schema / value**: `schema.client["C_CSPlayerPawn"]` → schema.Type (GetFieldOffset, GetFields, GetFieldType, GetSize, call with pointer to wrap); value objects: DeclaredClass:GetField/SetField, AtomicCollection:Value(), View:Cast.
- **memory** (spec): CreateInterface, FindPattern(module, pattern, find_all?), BindVirtual(module, iface, index, ...ctypes), VirtualThunk, BindPattern.
- **projection**: WorldToScreen(Rounded), WorldToClip, ClipToScreen, Matrix, Sphere, Ellipsoid(Clipped), SphereEllipse, Camera, ClipLineToScreen.
- **time**: GetEpochMilliseconds, GetUnixTime, GetLocalTime, Format(fmt, t?), Schedule(delay, fn, ...). **log**: Print, Console, Event(icon, color, ...). **utils.clipboard** (get/assign).
- **http**: Get/Head/Post/Put/Delete/Patch(url, options?, cb(res{status, body, error})), options {headers, params, json, timeout, cookie, authorization}; `http.Cookies()`. **websocket.Connect(url, opts?, {open, message, close, error})** → Socket:Send/Close/State.
- **filesystem** (root `cs2/game/bin/win64/`): Read(path, binary?), Write, Delete, Folder, List(path, filter?), Info. **json** (cjson-style: encode/decode + tuning), **msgpack** (pack/unpack).
- **esp**: AddItem/AddText/AddBar(category, name, …, position?) → Element (`.value`, AddGroup). **indicators.Create(id)** → Item: AddText, AddLines, AddSpinner, AddIcon. **particles.Create(path, opts?)** → SetControlPoint, SetEntity, SetPath, Destroy; Register. **panorama**: Compile(js, panel?), DispatchEvent, RegisterForUnhandledEvent, CreatePanel. **sounds**: PlayFile, PlayEvent(event, origin, opts?).
- **cloud**: GetUser, GetUsername, GetScript, GetConfig, ReadResource. **hwmon**: fps (average/min/max/1% low), cpu/gpu/memory stats. **netchan**: latency/loss/packet fields, RemoteFrametime. **nav**: IsLoaded, Snap, GetDistance, FindPath. **motion**: WalkTo(target, opts?), Active, Status. **ragebot**: IsMouseOverrideActive, GetQuickPeekState; `ragebot.Shot` fields (target, damage, hitgroup, hitchance, result…). **random**: Int, Float, GaussianFloat, Stream(seed). **protobuf**: TextMsg, SayText, SayText2.

## Legacy ↔ spec quick map
| Legacy | Spec |
|---|---|
| `events.on("paint", fn)` | `events.render:Set(fn)` |
| `events.on("createmove", fn(cmd))` | `events.createmove:Set(fn(cmd, player))` |
| `ui.tab(n):group(g):checkbox(x, d)` | `ui.AddTab(n):AddGroup(g):AddToggle(x, d)` |
| `el:get()` | `v.value` / `v:Get()` |
| `render.rect_filled(x,y,w,h,c,r)` | `render.DrawRect(Vector2D(x,y), Vector2D(w,h), Color(...), r)` |
| `render.text(x,y,c,t,flags,size,font)` | `render.DrawText(Vector2D(x,y), c, font, flags, t)` |
| `entity.local_pawn()` | `entity.GetLocalPlayerPawn()` |
| `pawn:origin()` | `pawn:GetAbsOrigin()` |
| `trace.line(a,b,skip)` | `trace.Ray(a, b, trace.Filter(skip))` |
| `globals.curtime()` | `globals.curtime` |
| `client.delay(s, fn)` | `time.Schedule(s, fn)` |
| `vector()` / `color()` | `Vector()` / `Color()` |

## Checklist when writing/reviewing a script
1. Which API? Legacy unless told otherwise; flag any spec-only calls.
2. Draw calls only in `paint`; traces/simulate only in createmove/frame_stage/game events.
3. Never cache `wl.cmd`, `wl.view`, `wl.event` beyond their callback.
4. nil-check `entity.local_pawn()`, `world_to_screen`, `bbox()`, `weapon()`.
5. Load fonts/images once; ≤256 textures, ≤64 tabs, ≤64 hooks.
6. Insecure features (`ffi`, `memory`, `file`, `http`, `hooks`, `entity:set`, clipboard, new math types) → guard with `client.insecure()`.
7. Don't pass `Vector`/`Color` cdata to legacy natives.
8. Clean up in `events.on("unload", ...)`.
