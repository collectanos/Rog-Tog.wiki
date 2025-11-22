# Weapons

All weapons are defined in JSON format. They can be added via the base game or mods.

---

## 🔧 How to Add a Weapon

1. Create a JSON file (e.g. `weapons/my_gun.json`):
```json
{
  "MyGun": {
    "race": "blue",
    "dmg": 45,
    "reload": 900,
    "type_shoot": 2,
    "delay": 200,
    "bullet_per_clip": 8,
    "auto_shoot": false,
    "count_clip": 3,
    "die": 2000,
    "image": "img/weapons/my_gun.png",
    "bullet_shape": "circle",
    "bullet_color": [255, 165, 0]
  }
}
```

2. Register it in a mod’s `Init.json`:
```json
{
  "weapon": ["weapons/my_gun.json"]
}
```

> ⚠️ The top-level key (`"MyGun"`) is the **weapon ID** — must be unique.

---

## 📚 Weapon JSON Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `race` | string | ✅ | Rarity: `"green"`, `"blue"`, `"red"`, `"gold"` |
| `dmg` | number | ✅ | Damage per bullet |
| `reload` | number | ✅ | Reload time (ms) |
| `type_shoot` | number | ✅ | Shooting pattern: `1` = single, `2` = 3-way, `3` = 8-way star |
| `delay` | number | ✅ | Delay between shots (ms) |
| `bullet_per_clip` | number | ✅ | Bullets per clip (`-1` = infinite) |
| `auto_shoot` | boolean | ✅ | `true` = hold to fire, `false` = click to fire |
| `count_clip` | number | ✅ | Total clips (`-1` = infinite) |
| `die` | number | ✅ | Bullet lifetime (ms) |
| `image` | string | ✅ | Path to weapon icon (relative to mod root) |
| `bullet_shape` | string | ❌ | Bullet shape: `"square"` (default), `"circle"`, `"triangle"`, `"oval"`, `"rectangle"` |
| `bullet_color` | array[3] | ❌ | Bullet RGB color `[R, G, B]` (e.g. `[255,165,0]`). Default: yellow for player, red for enemies |

> 🔹 All **required fields** must be present — missing ones cause crashes.  
> 🔹 Paths in `image` are resolved from the **mod folder root**.  
> 🔹 `bullet_shape` and `bullet_color` affect only *visuals* — not gameplay.
