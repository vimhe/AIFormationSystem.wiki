Welcome to the AIFormationSystem wiki!

# How to  run example project .

 1.  Buy plugins "Spawn System", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "SpawnAI" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "SpawnAI" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/e567ab48-4950-475f-b04d-f13ed31ae7b3)

5. There are multiple ways to trigger enemy spawning in one scene in the sample project.

For data accuracy, when you test a particular example, you can uncheck the StartActive of the other three.

![image](https://github.com/user-attachments/assets/e6690856-0acc-48e0-b9de-2921a354eb22)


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
* Config: Ability,Character,Item,Weapon Data
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/JHP-QARHUlM)