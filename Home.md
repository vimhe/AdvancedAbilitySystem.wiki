Welcome to the Advanced-Ability-System wiki!

# How to  run example project .

 1.  Buy plugins "Advanced Ability System", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "AdvancedAbilitySystem" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "AdvancedAbilitySystem" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/dde0c74a-15b9-4ce2-a7e3-66db36f2acba)

# How to create ability , for example spider melee attack

1、Open DT_CharacterPrototype,add role data

![image](https://github.com/user-attachments/assets/a6b3a346-e6e5-48a7-9326-c9d63769b980)

add Default skill

Open Role Blueprint, set "character prototype ID" Corresponding to the table above

![image](https://github.com/user-attachments/assets/f38c6dd3-6da7-4f1f-9cec-6b034db6a12f)

2、Open DT_Ability ,and add gameplay ability

![image](https://github.com/user-attachments/assets/f1bc29cf-744f-4f99-8222-06d5a3d8f0df)

![image](https://github.com/user-attachments/assets/60fb4635-d722-4963-a90f-d932dd8d587d)

3、Create Anim Montage. add dynamic hit notify

![image](https://github.com/user-attachments/assets/4dcc20c0-2e03-41c6-9af4-56c010bbb3da)

4、How enemy release ability

Set Behavior Tree param.

![image](https://github.com/user-attachments/assets/ccfd97da-8234-46c1-b113-170b6695ba43)

Set "SelectActionKey" Corresponding to the table DT_CharacterPrototype.

Open Role Blueprint, Set behavior Tree, set aicontroller

![image](https://github.com/user-attachments/assets/17a4fb60-5c50-4e10-a536-65db7436f865)

![image](https://github.com/user-attachments/assets/f319ae9b-53b7-40bb-a652-6853a074a6ea)

5、AIController Run Behavior Tree on Possess Function.

![image](https://github.com/user-attachments/assets/05688487-b98a-4670-b778-296a766a591a)

# How to release ability for BP_Player 

The difference from the above steps is that the enemy automatically releases skills through the behavior tree

The player releases ability by pressing buttons

Input Action Bind Skill Key

![image](https://github.com/user-attachments/assets/7cb60fa6-36f6-4906-8fce-c9f97035f321)


# Blueprint Description

* Assets: Character/Enemy Skelemesh,Animation,Material
* Blueprints: PlayerCharacter,EnemyCharacter, GameMode , GAS, BehaviorTree
* Config: Wave,Ability,CharacterPrototype,Item,Weapon,Projectile
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/RTfTRDdmGVI)