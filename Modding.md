# Here you will learn how to create mods for Rog-Togs!

***

### The structure of mods:
* The folder where the sprites are stored is called "Any Name".(the folder should be in the mod folder)

1. `Sprites`

* The mod folder
1. `logo (128x128)`
2. `init.json`
3. `"Weapons" folder (if the mod adds weapons)`

* init.json

`"logo": "test.jpg",`

`"title": "test mod",`

`"description": "test",`

`"version": "0.0.1",`

`"author": "Kokram"`
***
# Properties
## race
```Type: String```

```Description: Determines the weapon's tier and rarity.```

```Possible Values:
"green": Common weapons
"blue": Uncommon weapons
"red": Rare weapons
"gold": Legendary weapons
```

***

## dmg
```Type: Integer```

```Description: The base damage dealt by each bullet.```

```Range: 10-200```

> [!IMPORTANT] 
> Higher tier weapons should generally have higher damage.

***

# reload
```Type: Integer```

Description: Time in milliseconds to reload the weapon.
Range: 50-5000
Note: This significantly affects weapon balance.
type_shoot
Type: Integer
Description: Determines the shooting pattern of the weapon.
Possible Values:
1: Single shot
2: Triple spread
3: Eight-directional burst
delay
Type: Integer
Description: Time in milliseconds between shots.
Range: 1-1000
Note: Lower values result in a faster firing rate.
bullet_per_clip
Type: Integer
Description: Number of bullets in each magazine.
Range: 1-5000, or -1 for infinite
Note: Use -1 for weapons that don't need reloading.
auto_shoot
Type: Boolean
Description: Determines if the weapon can be fired by holding the shoot button.
Possible Values:
true: Automatic fire
false: Semi-automatic (requires button press for each shot)
count_clip
Type: Integer
Description: Total number of magazines the weapon has.
Range: 1-5000, or -1 for infinite
Note: Use -1 for weapons with unlimited ammo.
die
Type: Integer
Description: Lifetime of bullets in milliseconds before they disappear.
Range: 500-3000
Note: Affects the effective range of the weapon.
image
Type: String
Description: Path to the weapon's sprite image, relative to your mod's directory.
Format: PNG recommended
Size: 32x32 pixels ideal
### Support for mods:
- [Weapons](https://github.com/collectanos/Rog-Tog/wiki/Weapons)