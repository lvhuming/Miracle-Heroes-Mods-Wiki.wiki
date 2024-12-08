## Welcome to the Miracle Heroes Mod Development Wiki!
**The Mod development tutorial includes:**
* [Preface](https://github.com/lvhuming/Miracle-Heroes-Mods-Wiki/wiki/English#preface)
* [Installation Environment](https://github.com/lvhuming/Miracle-Heroes-Mods-Wiki/wiki/English#installation-environment)
* [Mod Introduction](https://github.com/lvhuming/Miracle-Heroes-Mods-Wiki/wiki/English#mod-introduction)
* [Share Mod](https://github.com/lvhuming/Miracle-Heroes-Mods-Wiki/wiki/English#share-mod)

## Preface
《Miracle Heroes》is developed using Unreal Engine 5.4.4. In the Mod project, we have opened up 70% of the content, allowing players to access and create mods according to their needs.

[Steam](https://store.steampowered.com/app/3095600/_/)

## Installation Environment
Download the Unreal Engine (version 5.4.4) from [EPIC](https://store.epicgames.com/en-US/).

<img src="https://github.com/user-attachments/assets/4a0e0b57-ea2d-4eb2-bf85-460ffff33a91" width="50%">
<img src="https://github.com/user-attachments/assets/f33e45cb-5407-42bd-8f83-86859addf8a9" width="50%">

Download the Mod project on Steam.   
(If the ModKit is not visible, you may need to enable tools in the categories section by checking the relevant option.)

<img src="https://github.com/user-attachments/assets/0096c5cc-ae3a-4bcb-88da-a7f1582be214" width="50%">

Double-click `AnimalBrothers.uproject` to open the Mod project.

You can also download ModKit through SteamCMD. Specific steps: https://steamcommunity.com/app/3095600/discussions/0/594008672803430311/

# Mod Introduction
## How to Create a Mod?
1. First, create a new plugin and name your GameFeature (it's best not to duplicate names with other mods, preferably consistent with the Mod name).

<img src="https://github.com/user-attachments/assets/c4db0c98-0173-4395-81d7-289d005ac9c0" width="50%">

![image](https://github.com/user-attachments/assets/a3ccb205-eece-473c-b6b1-7fc197d85446)

2. You can find the newly created plugin in the Plugins directory and set its initial state to Active. All resources used by the Mod should be placed in this plugin directory afterward.

![image](https://github.com/user-attachments/assets/ea502230-e1ce-412f-a8d9-a1e535b3c522)

3. Congratulations, your first Mod plugin has been successfully created!

## How to Define New Items?
All items in the game are based on `BP_ToolBase` (/Game/Blueprints/Items/Tools/BP_ToolBase).

1. Create a new Actor in the plugin directory that inherits from `BP_ToolBase`.

<img src="https://github.com/user-attachments/assets/1065d882-4787-4a1d-b6e5-eda78abf71c8" width="50%">

2. Configure the item's attributes:
   * `NeedSpawnActor`: Indicates whether the Actor needs to be generated in the world. For items that only add attributes, keep this false unless your item has special functions.
   * `AddAttribute`: The attribute influenced by the item.
   * `NeedAddWorldAttribute`: Whether the item will affect world attributes.
   * `WorldAddAttribute`: World attributes to be influenced.
   * `ItemAttTag`: The tag of the item (heroes configured with this tag are more likely to find this item).
   ![image](https://github.com/user-attachments/assets/9e6c8b00-e236-42fe-9f66-cd1487e5783f)
   * `ItemInfoConfig.ItemName`: The name of the item.
   * `ItemInfoConfig.ItemSubtitle`: The tag of the item (like: item | unique) (just a label with no functionality).
   * `ItemInfoConfig.ItemDescription`: Detailed explanation of the item.
   * `ItemInfoConfig.ItemTag`: The unique tag of the item.
   * `ItemInfoConfig.ItemLevel`: The level of the item (0-3).
   * `ItemInfoConfig.ItemValue`: The base price of the item.
   * `ItemInfoConfig.MaxStacking`: Maximum stack size of the item.
   * `ItemInfoConfig.Icon`: Icon of the item.
   * `ItemInfoConfig.UpdateItems`: Other items the item can be combined with to create a new one (currently only for weapons and equipment).
   ![image](https://github.com/user-attachments/assets/cd9f5b28-d2fa-457a-ac1a-aed9ae0523c7)

## How to Define New Weapons?
All weapons in the game are based on `BP_WeaponBase` (/Game/Blueprints/Items/Weapons/BP_WeaponBase).

There are separate base classes for melee and ranged weapons (most cases inherit from these two classes).
* Melee Weapons: `BP_WeaponMelee` (/Game/Blueprints/Items/Weapons/BP_WeaponMelee).
* Ranged Weapons: `BP_WeaponRemoteBase` (/Game/Blueprints/Items/Weapons/BP_WeaponRemoteBase).
![image](https://github.com/user-attachments/assets/9c05721d-5463-40aa-9e26-755dd60177a4)

### Define Melee Weapons
* `CharacteAddTag`: Affected by player attribute additions (e.g., 100% melee damage as in the image).
* `CharacterAddRangeMultip`: Percentage of player attack range addition.
* `AttackRangeMin`: Minimum attack range.
* `Entrys`: Synergy.
* `WeaponDefaultAttribute`: Default attributes of the weapon.
* `WeaponAddAttribute`: Bonus to player's attributes.
* `TraceRadius`: Damage detection radius.
* `StartDamageSocket`: Damage detection start socket.
* `EndDamageSocket`: Damage detection end socket.
* `TraceNum`: Detection density.
* `AttackMode`: Attack mode.
* `SwingingAttack`: Swiping attack configuration.
* `ThornAttack`: Piercing attack configuration.
* `SmashingAttack`: Smashing attack configuration.
<img src="https://github.com/user-attachments/assets/67e5cc39-ca85-4923-bec5-a9f15784a05b" width="70%">

* `ItemInfoConfig.NextLevelActor`: Next level weapon.
* `ItemInfoConfig.UpdateItems`: Items required for an upgrade.
<img src="https://github.com/user-attachments/assets/b26f4f41-53c4-433b-805c-ff6ab771209a" width="70%">

### Define Ranged Weapons
* `Rotation Speed`: Weapon rotation speed.
* `AimSpeed`: Weapon aiming speed.
* `Start Shoot`: Immediately triggers shooting (does not use Montage to control shooting, commonly used for firearms).
* `ShootNum`: Number of shootings (if 0, indicates no need to reload, can shoot continuously).
* `CoolingDuration`: Reload cooling time.
* `ShootMontage`: Shooting animation.
* `ReloadMontage`: Reload animation.
* `Arrow`: Arrow class.
* `ArrowSocket`: Socket where arrows are generated.
* `ShowArrowClass`: Generated arrows (for display purposes).
<img src="https://github.com/user-attachments/assets/806124cd-4bb5-4873-a767-666602d5fcba" width="70%">

Projectile Configuration:
* `AmmunitionObjectPool`: Bullet object pool.
* `Destroy Time`: Bullet destruction time.
* `Trace Radius`: Bullet damage detection radius.
* `Speed`: Bullet flight speed.
![image](https://github.com/user-attachments/assets/2223bb59-dee7-426e-a1d6-dd8ba065e8f4)

### Add the Item (Weapon) to the Card Pool
Create a new Component and add the following logic.
![image](https://github.com/user-attachments/assets/a6114c66-4d5c-4e4c-b8cc-e85c7fa88db1)
In GameFeature, add the following configuration.
![image](https://github.com/user-attachments/assets/699fdea6-e325-4ecf-be7b-da522f965bb5)

## How to Define New Heroes?
All heroes inherit from `BP_MainCharacter` (/Game/Blueprints/Character/Main/BP_MainCharacter).

`BP_MainCharacter_WithSkill` is the base class for heroes with active skills.

### Define Hero Attributes
1. Create a new Actor in the plugin directory that inherits from `BP_MainCharacter`.

2. Define the hero's attributes:
   * `HeroDetails.HeroName`: Hero's name.
   * `HeroDetails.briefintroduction`: Hero title.
   * `HeroDetails.HeroStory`: Hero's story.
   * `HeroDetails.HeroIcon`: Hero icon.
   * `HeroDetails.HeroDetails`: Detailed description of the hero (abilities).
   * `HeroDetails.StartSelectWeapon`: Weapons the hero can choose initially.
   * `HeroDetails.StartHas`: Items or weapons the hero starts with.
   * `HeroDetails.Level`: Hero difficulty (currently doesn't affect anything).
   * `HeroAddAttributes`: Attributes the hero initially possesses.
   * `HeroAddWorldAttributes`: World attributes affected by the hero.
   * `AddPercentageAttributes`: Percentage additions affecting the hero.
   * `UpgradeAddAttribute`: Attributes increased upon hero upgrade.
   * `Vampire Max Add Health Setting`: Maximum health drained per second.
   * `DefaultSpeed`: Default movement speed.
   * `MaxWeapons`: Maximum number of weapons.
   * `NotAddWeaponAndToolTags`: Tags for weapons or items that cannot be found.
   * `Add Tool Probability By Attribute`: Probability of finding items influenced by attributes.
   * `Add Tool Probability By ItemTag`: Probability of finding items influenced by tags.
   * `Add Weapon Probability By Entry`: Probability of finding weapons influenced by synergy.
   * `Add Weapon Probability By ItemTag`: Probability of finding weapons influenced by tags.
   ![image](https://github.com/user-attachments/assets/e88889b2-c13e-4cb3-a708-27f6d8177eb7)


Note that the attribute ID of the hero must be regenerated, otherwise in multiplayer games, the hero cannot be initialized
![image](https://github.com/user-attachments/assets/21607f8f-eda3-4415-a8f5-630742dbc8fd)

### Add Hero to Selection List?
Create a new Component and add the following logic.
![image](https://github.com/user-attachments/assets/a3f6e2ed-604a-415c-9c55-27d78a16d0b8)

In GameFeature, add the following configuration (add to `BP_CreateManager`).
![image](https://github.com/user-attachments/assets/c8fb409d-c1a7-4258-bf0f-ae0a013afeaa)

## How to Add New Levels?
New levels should start by copying `ExampleLevel` (/Game/Level/ExampleLevel) into the plugin directory.

`PostProcessVolume`: Must add `Post` label (otherwise the graphics settings system cannot recognize it).

<img src="https://github.com/user-attachments/assets/7514d6e9-1ecd-47e3-ac51-4236e7a1926f" width="60%">

`BP_WorldManager`: Manages the level

* `DifficultyBonus`: World attributes influenced by the level.
* `Enemy Max Num`: Maximum number of monsters allowed in the level.
* `BGMSounds`: Random background music.
<img src="https://github.com/user-attachments/assets/b0adb723-4760-4b34-8852-51a0168295d6" width="60%">

`BP_CheckKillBox`: Players or monsters falling onto this box will be processed (e.g., players sent to spawn, monsters destroyed).

### Add Level to Selection List?
Create a new Component and add the following logic.
![image](https://github.com/user-attachments/assets/9c8b26a5-5417-4359-826d-3040001a55ec)
**Level Configuration Information:**

* `LevelName`: Name of the level.
* `LevelDetail`: Detailed introduction of the level.
* `LevelIcon`: Icon of the level.
* `Difficulty`: Level difficulty (0-5) (just for display).
* `LevelPath`: Level path (e.g., /ExampleMod/NewLevel/NewLevel).
* `LevelSetttings`: Level difficulty settings (can be obtained from previous difficulties, like `DT_TempleLevelSettings_00`).
* `LevelRowName`: ID recorded after the level is cleared (format must be: name_number, e.g., NewLevel_0).
* `CheckLock`: Confirm whether the level is unlocked by pre-clearance (leave empty for no unlocking requirement; if required, add `LevelRowName`).
* `Endless`: Whether it is an endless level.

In GameFeature, add the following configuration (add to `BP_CreateManager`).
![image](https://github.com/user-attachments/assets/cc933c49-65e0-4412-a4bc-3d917ac7f69a)

## How to Add New Mutations?
All mutations inherit from `BP_AlienationBase` (/Game/Blueprints/Datas/Alienation/BP_AlienationBase).

`BP_AlienationLevelNum` is mutated based on the number of waves.
Mutation attribute configuration:

* `EndLevel`: Duration of the mutation's wave.
* `AlienationData.Name`: Name of the mutation.
* `AlienationData.ICON`: Icon of the mutation.
* `AlienationData.Detail`: Detailed description of the mutation.
* `AlienationData.Actor`: Actor generated by the mutation (fill with Actor itself).
* `AlienationData.OnlyMultiple`: Whether the mutation only appears in multiplayer mode.
* `AlienationData.AddAttribute`: Attributes added by the mutation.
* `AlienationData.WorldAddAttribute`: World attributes added by the mutation.
* `AlienationData.ID`: ID of the mutation (a new ID needs to be generated).
![image](https://github.com/user-attachments/assets/17a659ef-cbaa-47a0-bc1c-4d123cfd7df5)

Mutations will call `init` upon being generated or loaded.

![image](https://github.com/user-attachments/assets/f5591fbe-fe6a-431d-8914-7bbabde12b52)

### Add Mutation to Random List
Create a new Component and add the following logic.

![image](https://github.com/user-attachments/assets/08acbc3c-4ebf-4188-8d83-01b730eda351)

In `GameFeature`, add the following configuration (add to `BP_WorldManager`).

![image](https://github.com/user-attachments/assets/60f0ee85-ceb4-43ef-99a9-9e147ee1e83a)

## How to Add New Enemies?
All enemies inherit from `BP_EnemyBase` (/Game/Blueprints/Character/Enemy/BP_EnemyBase).

There are different types of enemies:

* `BP_Enemy_MoveToCharacter`: Moves towards the player.
* `BP_Enemy_Out`: Avoids the player.
* `BP_Enemy_Shoot`: Shoots the player from a distance.
* `BP_Enemy_Sprint`: Charges the player.

1. Create an Actor in the plugin directory that inherits from one of these types.

2. Create a new object pool for the enemy.
![image](https://github.com/user-attachments/assets/74fba3c7-9755-4e26-be7a-03251aec0c1c)
![image](https://github.com/user-attachments/assets/7dd64dc8-746b-417d-9bf5-3d482f0f526f)

3. Copy the previous monster data table,Configure enemy generation in `DT_TempleLevelSettings_00`.
![image](https://github.com/user-attachments/assets/32fe4399-ff8b-48b9-b5aa-8cb9069a4299)

* `EnemyPool`: Enemy object pool.
* `StatTime`: Time when enemies start spawning.
* `EndTime`: Time when enemies stop spawning.
* `SpawnInterval`: Spawn interval.
* `SpawnNumLine`: Spawn curve to control the number of spawns (changes the number of spawns over time).
* `SpawnType`: Spawn type (clustered or distributed).
* `AttributeBonus`: Adjustment of monster attributes (e.g., 50% health adjustment).
![image](https://github.com/user-attachments/assets/c896843a-b366-4f08-9b7f-70c5352959ba)

### Define Enemy Attributes

* `GetMoney`: Drops money.
* `GetEXP`: Drops experience.
* `Probabilityofdroppeditems`: Probability of dropping items.
* `DefaultSpeed`: Default movement speed.
* `AnimSpeed`: Animation playback speed (ensures character movement animation matches actual movement).
* `IsBoss`: Is it a boss?
* `CanMove`: Can it move?
* `DefaultAttribute`: Initial attributes of the enemy.
* `LevelNumAddAttribute`: Attribute growth per wave.
* `EnemyDetails.EnemyName`: Enemy name.
* `EnemyDetails.EnemyIcon`: Enemy icon.
* `EnemyDetails.EnemyDetails`: Detailed introduction of the enemy.
* `EnemyDetails.EnemyType`: Type of the enemy.
* `CheckAttackCharacterTime`: Re-target player at regular intervals.
* `MoveRandomRadius`: Random move radius.
* `AttackRange`: Attack range.
![image](https://github.com/user-attachments/assets/fa9e2eaa-b0ec-4225-9cbf-32026c61bdfc)

### Wave Configuration

* `LevelDuration`: Duration of the wave.
* `EnemySettings`: Enemy configuration for the wave.
* `SelectMutation`: Whether to select mutations for the wave.
* `LevelSpawnClass`: Actors spawned during this wave (currently for spawning bosses, can serve other purposes).
* `LevelTipMessage`: Message displayed before the wave begins.
![image](https://github.com/user-attachments/assets/5a368c8b-3ea9-4a60-8bc6-bae790880b7b)

## How to Test Mods in the Editor?
Set the Mod status to Active to activate it.
![image](https://github.com/user-attachments/assets/7add336b-e668-47ce-83c1-66aada3b5e3d)

In the game, you can press Alt+Shift+O to open the test menu

![image](https://github.com/user-attachments/assets/46c8a314-dfa0-4abf-aeb8-53fe97402f8a)

## Begin Mod Packaging
1. Click to open the packaging interface.
![image](https://github.com/user-attachments/assets/6518891a-99e0-4b42-9433-4c1e72e9b383)

2. Before creating a Mod, you need to fill in some basic information:

   * `GameFeatureName`: Name of the GameFeature.
   * `ModName`: Name of the Mod.
   * `Version`: Version number of the Mod.
   * `Author`: Author of the Mod.
   * `ModIntroduction`: Detailed information about the Mod.
   * `IsOnline`: Whether the Mod supports online play.
![image](https://github.com/user-attachments/assets/a9422269-3611-46ea-80c6-fb51e87823fa)

3. Click `CookMod` and wait for completion, then click `PackageMod`. 

The Mod files will be saved in the `\AnimalBrothers\Saved\Mods` directory.

## Share Mod
### Upload to Steam Workshop

Before uploading, please ensure that the Steam client is open and open UGC.exe to upload items
![image](https://github.com/user-attachments/assets/16102837-f7fe-46ac-ac47-4381e9e35c04)

![image](https://github.com/user-attachments/assets/7ad42323-fcbd-4ea1-b788-030b16dfd0f9)


Upload attribute instructions:

* `FileID`: Steam's item ID. Set to empty to create a new Mod; to update a Mod, fill in the existing ID.
* `ItemPreviewIMG`: Preview image of the Steam Mod.(Jpg or PNG of 512X512 is less than 1MB)
* `Visibility`: Whether the Mod is publicly visible.
* `ItemTags`: Tags for the Mod (separated by commas).
* To make the Mod visible, you must agree to the Workshop terms.
![image](https://github.com/user-attachments/assets/b82ad24a-38b2-4de4-bc67-e0889ff7d350)

### Other Ways to Install Mods

Copy the Mod files to the game's Mod directory (`AnimalBrothers\Content\Paks\Mods\`).

Restart the game to see the Mod.

## Attributes Overview
`Content/Blueprints/Datas/` : File Location

* `DT_CharacterAtt`: Player character attributes
* `DT_EnemyAtt`: Enemy attributes
* `DT_WeaponAtt`: Weapon attributes
* `DT_WorldAtt`: World attributes

# Lifecycle in the Game
`Content/Blueprints/Manager/` : File Location

* `BP_WorldManager`: Manages the start and end of waves
* `BP_CreateManager`: Pre-game creation manager
* `BP_SpawnEnemyTimer`: Enemy spawner
* `BP_SpawnRandom`: Boss and leader generator
* `BP_CheckKillBox`: Manages characters falling out of the map

* `BP_Inventory`: Player's inventory, can be overridden and customized
* `BP_ToolSysteam`: Player refresh and synthesis system, can be overridden and customized
  * For reference, see the `BP_Warrior_Tribe` hero.

## In-Game Interfaces
* `BPI_World`: Enables the execution of custom code during the game lifecycle

![image](https://github.com/user-attachments/assets/755bfb3f-b9c7-4dfc-b7d2-1573066880d6)

![image](https://github.com/user-attachments/assets/5e8e0a48-4d06-4fc5-893f-9fe7045ce3a2)

# Project Directory Structure
![image](https://github.com/user-attachments/assets/c10b992d-a61f-434e-8c85-bc1d70f049fb)

- `Content/`
  - `Blueprints/`
    - `Character/`
      - `Enemy/`: Definitions for all enemies
      - `Main/`: Definitions for all heroes
    - `Items/`: Definitions for all items
      - `Armors/`: Equipment items
      - `Tools/`: Usable items
      - `Weapons/`: Weapon items
    - `UMG/`: All UI elements
    - `Interface/`: Definitions for all interfaces

  - `EditorTools/`: Data tables are written into actors via `WBP_CreateActor`
    - `Data/`: All item data
      - `DT_ArmorInfo`: Equipment data table
      - `DT_EnemyInfoTable`: Enemy data table
      - `DT_HeroInfo`: Hero data table
      - `DT_ToolInfo`: Tool data table
      - `DT_WeaponInfo`: Weapon data table

  - `Level/`: Map files
    - `LevelSettings/`: Map enemy spawn configurations
      - `Temple/`: Endless enemy spawn definitions for difficulty levels 0-5

# FAQ
## Cannot Package Correctly
If the project cannot package correctly, ensure the plugin is enabled in the project. If the issue persists, try deleting the `Saved` folder.

## Cannot Find the Created Mod?
Ensure the plugin is enabled.
![image](https://github.com/user-attachments/assets/47fb2e0d-fed8-4ce7-ace4-9996a376d1d5)

## Note that Mod will only package the contents of the plugin directory
Note that Mods only package the content in the plugin directory, so any modifications made to the content in the project file will not take effect

## How to add GamePlayTag correctly?
1. Create a new data table in the plugin directory, inheriting from GameplayTagTableRow

![image]( https://github.com/user-attachments/assets/b28aa874-9ad1-4c70-9f8e-ca606889b723 )

2. Add data tables in project settings

![image]( https://github.com/user-attachments/assets/9a7b4ae2-c144-4a65-8cfa-27e939ec0f4f )

## How to debug mods. View running logs?

Switch Steam to the ModDebug branch. This branch is packaged using the beta version, and the logs can be seen in the directory

![image](https://github.com/user-attachments/assets/1920fea8-b926-4394-b61c-17b357719f38)

