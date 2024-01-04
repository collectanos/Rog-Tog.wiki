# Weapons
## Initialization:
* Add it to `Init.json` line with all json
`"weapon": ["weapons/test1.json", "weapons/test2.json"]`
## Json structure:

	"Test": {
		"race": "green",
		"dmg": 50
		"reload": 50,
		"type_shoot": 2,
		"delay": 150,
		"bullet_per_clip": -1,
		"auto_shoot": false,
		"count_clip": -1,
		"die": 1500,
		"image": "img/test.png"
	        }

***
## Json keys:
### 
`Test` = Name of the weapon
### 
`race` = rarity 
* `green` - 60%
* `blue` - 40%
* `red` - 20%
* `gold` - 5%
### 
`dmg` = damage
### 
`reload` = recharge time (milliseconds)
### 
`type_shoot` = type of shot
* 1 = `one bullet`
* 2 = `shotgun`
* 3 = `star`
### 
`delay` = delay between shots (milliseconds)
### 
`bullet_per_clip` = the number of cartridges in the magazine
###
`auto_shoot` = if you hold down the mouse, will it continue to shoot or not
###
`count_clip` = number of weapon clips
###
`die` = the time after which the bullet will disappear