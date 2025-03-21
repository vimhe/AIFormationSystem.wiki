Welcome to the AIFormationSystem wiki!

# How to  run example project .

 1.  Buy plugins "AI Formation System", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "AIFormationSystem" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "AIFormationSystem" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/559d5c8a-7b78-461e-9e26-fc7e550ccec4)

# How to modify and add ai formation data

![image](https://github.com/user-attachments/assets/9f9fc20d-dcce-48c1-9d5d-5a6fa34318bc)

"FormationLocation" is the formation when chasing, and "FormationLocationC" is the formation when almost catching up

Configure the corresponding formation according to the number of enemies. The current example provides a formation configuration for 1-10 enemies.

# Debug commands

Enter "AI.Formation.Debug" in the console to see the current formation point movement details.

![image](https://github.com/user-attachments/assets/15bae6da-cfe3-4585-b5a8-7459df6b3344)

# Spawn AI Wave Data detail

![image](https://github.com/user-attachments/assets/2556f50d-8df9-4901-97ed-0c43689fee7d)

EnemyClass: Enemy Types 
SpawnCount: Initial generation count
SpawnPointTag: Spawn Tags
IsNecessary:Is it a necessary target? When the necessary target enemy is killed, no new enemies will be refreshed.
ReplenishDelay:Supplement delay, when the replenishment conditions change, delay the generation for this period of time
ReplenishCount:	One-time replenishment quantity
MinCountInMap:If the number is less than this, then start replenishing
SpawnCountLimit :The upper limit of the number of generated will end this configuration when the total number of generated is greater than this number

# How to add weapon data.

1. Add weapon attack item hitter.

![image](https://github.com/user-attachments/assets/c1232283-667e-4159-916c-c9fb6214aace)

2. Add scene weapon Item to pick

![image](https://github.com/user-attachments/assets/52e6ac7e-644c-4c7e-8cab-9d39e0dc48d3)

ResID: find data in DT_Item by ResID.

3. Add NormalAttack Ability And Weapon Ability

![image](https://github.com/user-attachments/assets/d879bf1d-8260-400c-a76e-1f44b715ade4)
 
4. Open DT_WeaponData, add new weapon data, modify data

![image](https://github.com/user-attachments/assets/38a570fe-3af5-4735-b2d7-ef21e7af84e6)

Ability: Normal Attack corresponding skills
WeaponDetails: Weapon Common State,Battle State 
               Weapon Slot and weapon blueprint class 
 

# Blueprint Description

* Assets: Character|Weapon Skelemesh,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage
* Config: Ability,Character,Item,Weapon,AIFormation Data
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/5IJ4GldFbck)