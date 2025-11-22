# Modding

## 📁 Structure of a Mod

A mod is a folder placed in `Data/mods/`. Its structure must be:

```
your_mod/
├── Init.json
├── logo.png
├── img/
│   └── weapons/
│       └── your_weapon_icon.png
└── weapons/
    └── your_weapon.json
```

> All paths in JSON are **relative to the mod folder root**.

---

## 📄 `Init.json`

This file describes the mod and lists its content. Required fields:

```json
{
  "title": "My Mod",
  "version": "1.0.0",
  "author": "YourName",
  "logo": "logo.png",
  "description": "Adds new weapons.",
  "weapon": [
    "weapons/weapon1.json",
    "weapons/weapon2.json"
  ]
}
```

- `title`, `version`, `author`, `logo`, `description`, `weapon` — **required**.
- `logo` must be a valid image file in the mod root.
- `weapon` is an array of paths to weapon JSON files (relative to mod root).

---

## 🔌 Enabling a Mod

1. Place your mod folder into `Data/mods/`.
2. Launch the game.
3. Go to **Mods** in main menu.
4. Click the mod card — a green indicator means it’s active.
5. Restart the game (or reload via `O` key in-game) for changes to apply.

Active mods are saved in `Data/json/Active_mod.json`.

---

## 📌 Important Notes

- The game loads `Data/json/Weapons.json` **first**, then merges all active mod weapons (`|=` operator).
- If two weapons have the same name, the **mod weapon overwrites** the base one.
- Weapon icons must be PNG or JPG. Recommended size: **32×32**.
- Paths in `image` fields inside weapon JSONs are resolved relative to the **mod folder**, e.g.:
  ```json
  "image": "img/weapons/laser.png"
  ```
  → loads `your_mod/img/weapons/laser.png`.