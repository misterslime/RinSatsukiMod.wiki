Patch notes for the Rin Satsuki mod.

##### Table of Contents
- [**v1.0**](#v10)
  - [v1.0.0.1](#v1001)
- [v1.0.1](#v101)
  - [v1.0.1.1](#v1011)
  - [v1.0.1.2](#v1012)
- [v1.0.2](#v102)
- [**v1.1**](#v11)
  - [v1.1.0.1](#v1101)
  - [v1.1.0.2](#v1102)
  - [v1.1.0.3](#v1103)
  - [v1.1.0.4](#v1104)
- [v1.1.1](#v111)
  - [v1.1.1.1](#v1111)
  - [v1.1.1.2](#v1112)
- [v1.1.2](#v112)
  - [v1.1.2.1](#v1121)
  - [v1.1.2.2](#v1122)
  - [v1.1.2.3](#v1123)
- [v1.1.3](#v113)
  - [v1.1.3.1](#v1131)
- [v1.1.4](#v114)
  - [v1.1.4.1](#v1141)
  - [v1.1.4.2](#v1142)
  - [v1.1.4.3](#v1143)
  - [v1.1.4.4](#v1144)
  - [v1.1.4.5](#v1145)
  - [v1.1.4.6](#v1146)
  - [v1.1.4.7](#v1147)
  - [v1.1.4.8](#v1148)
  - [v1.1.4.9](#v1149)
  - [v1.1.4.10](#v11410)
___
### v1.1.4.10:
###### Bugs
- Fixed potion descriptions.

### v1.1.4.9:
###### Changes
- Moved the equip texture of Rin's ribbon 1 pixel down.
- Kirin's Blessing no longer shows duration time.

### v1.1.4.8:
###### Changes
- Lowered the amount of sparkles that appear around the Kirin's gold leaf rings.
- Reworked chat messages again.
- Changed Decay's duration from 10/20 seconds to 5/10 seconds.
- Decay doesn't block out the entire screen anymore.
- Changed the animations of the Eye-Color Potion and the Return Potion.
- Increased the range of the Imperfect Slime.

## v1.1.4.7:
###### Changes
- Pure Sight now highlights Hallow tiles.

###### Bugs
- Potions didn't get consumed using the Quick Buff hotkey.

## v1.1.4.6:
###### Bugs
- Gold leaves summoned by the Kirin were too transparent.

## v1.1.4.5:
###### Changes
- Resprited the Illuminator Potion.

## v1.1.4.4:
###### Bugs
- Saving Potion didn't have a description.

## v1.1.4.3:
###### Changes
- Pure Sight now only requires either Bloodlily or Ebonstalk.
- Increased Pure Sight's duration to 15 minutes.
- Changed the Kirin's arrival message.
- Slightly decreased the sizes of the herb sprites.

###### Bugs
- Fixed a crash involving internal tile structures.
- Fixed a bug where mushrooms were invisible.

## v1.1.4.2:
###### Changes
- Tweaked the Kirin's census condition.

## v1.1.4.1:
###### Changes
- Mature herbs drop their items but don't drop seeds.
- Slightly lowered the chance that flowers will appear on planter boxes.
- Planter boxes no longer get highlighted by spelunker potions.
- Herbs get highlighted by spelunker potions.

###### Bugs
- Fairymint planter box did not place properly next to itself.

## v1.1.4:
###### Additions
- Added a recipe for planter boxes.
  - For if there isn't any room in the Dryad's shop.
  - Enabled in the config.

###### Changes
- The Kirin only teleports to the Queen statue.
- Rewrote one of the Kirin's lines.
- Herbs bloom and don't bloom at certain times.
  - Bloodlily and Ebonstalk both bloom during a full moon or a blood moon.
  - Fairymint only blooms during a solar eclipse or a new moon.
  - Lavashine blooms during sunrise. (between 4:30 AM and 7:30 AM)
  - Skynip always blooms during moonrise. (between 7:30 PM and 9:30 PM)
  - Glowthistle always blooms but doesn't stay bloomed.
- Changed the descriptions of a bunch of stuff in the config.
- Status messages are a part of the .lang file.
- Each time you throw a glowing potion at someone they get brighter.
  - Caps at 3 glowing levels.
- Removed the ability to add chat messages.
- Temporarily removed the new prefixes until I can get them too work.

###### Bugs
- The Kirin no longer clears modded buffs that the Nurse can't clear.

## v1.1.3.1:
###### Additions
- Added the ability to change the weight of a chat message.
- 1 new Kirin dialogue option.

###### Changes
- Tweaked the highlight colors of Pure Sight.
- Rewrote the code that adds chat messages using Mod.Call().
- Vanilla planter boxes merge with modded planter boxes.

## v1.1.3:
###### Additions
- Added the Super Herb Bag!
  - Opened by right-clicking it.
  - It contains 2-5 different hardmode herbs and seeds in stacks of 2-8.
  - Sold by the Kirin once all herbs have been discovered.
- 11 new accessory modifiers.
  - Increases either mana regen, endurance, or life regen.
  - A counterpart to Arcane that adds +20 max life.
- 1 new Kirin dialogue option.

###### Changes
- The Kirin sells herb bags if 2 mech bosses are defeated.
- Completely reworked everything internally.
  - The mod _should_ load and unload slightly faster.
- Glowing is now considered a Debuff.
- Changed the Kirin's teleport message.
  - It's red now.
- Next page only appears if there are more than two pages.
- Removed the ability to toggle the Kirin's flower walking.

###### Bugs
- Weeds didn't generate on planter boxes if the Kirin was dead/teleported away.
- The Kirin no longer lights critters on fire.

## v1.1.2.3:
###### Changes
- The Dryad sells planter boxes after bosses have been defeated.
- Planter boxes are sold for 1 silver.
- The alternate evil plant is sold after Golem is defeated.
  - Applies to planter boxes too.
- Weeds grow on planter boxes.

## v1.1.2.2:
###### Bugs
- Skynip and Glowthistle planter boxes weren't considered planter boxes.
- Hardmode herbs could be planted in places occupied by other hardmode herbs.

## v1.1.2.1:
###### Changes
- Planter boxes have a map entry.
- Plants now glow.
- The Kirin's attack animation is different.

###### Bugs
- Imperfect Slime's death messages didn't appear.

## v1.1.2:
###### Additions
- Added golden versions of the Candy Cane and Candy Apple.
- Added a new enemy: Imperfect Slime!
  - It starts out resting until the player gets close.
  - It inflicts Decay, which combines the effects of Blackout and Poison.
  - Immune to most player-inflicted debuffs.
  - Ignores mechanics that revive you.
- Added a new accessory: Star of Light
  - Grants immunity to decay.
  - 2% chance of dropping from Imperfect Slime. (4% in expert mode)
- 6 new death messages.
- 5 new kirin dialogue options.

###### Changes
- Pure Sight Potions and Purifying Potions are now lime rarity.
- The Kirin's ribbon disappears in parties.
  - Party Hat is higher.
- Glowing doesn't change the player's skin.

## v1.1.1.2:
###### Changes
- Slightly changed the Kirin's eye texture.
- The Kirin's eyes are open when 'attacking.'
- Planter boxes connect with eachother.

###### Bugs
- Plants didn't generate for everyone on multiplayer.

## v1.1.1.1:
###### Changes
- Nerfed the Kirin
  - Max life is 250
  - Defense is 15

###### Bugs
- The mod wouldn't unload properly

## v1.1.1:
###### Additions
- Added 2 new potions: Equalizer and Return.
  - Return Potion will return you to your last death position.
  - Equalizer Potion makes you receive half damage and deal half damage.
- 3 new Kirin dialogue quotes.

###### Changes
- Rearranged the Kirin's chat messages again.
- The Kirin's defense is now 22.
- Modded herbs can be planted on ALL the new planter boxes.
- Mushrooms can be broken in one hit.
- Mushroom tile sprites rotate depending on if their X position is odd or even.
- Seeds can be planted on tiles that their herb spawns on.

###### Bugs
- Skynip didn't generate in the sky.
- Hardmode plant tiles were invisible sometimes.
  - Please note that plants already generated will stay broken.
- Vanilla herbs could be placed in spots occupied by modded herbs.

## v1.1.0.4:
###### Additions
- Added Mod Calls for the mod.
- Modders can now add chat lines for the Kirin.

###### Changes
- _Completely_ overhauled the way chat lines are handled.

## v1.1.0.3:
###### Bugs
- The Kirin's heal spark inflicted Holy Inferno farther than it should.

## v1.1.0.2:
###### Changes
- Rearranged the Kirin's lines a bit.

###### Bugs
- Fixed a bug that caused chat messages to not work in multiplayer.
- Fixed a bug that stopped the Kirin's Curio Trader dialogue from happening.
- Fixed a bug that caused Skynip, Glowthistle, and Lavashine to unlock Fairymint.
- Fixed a bug that caused Stone Mushrooms to unlock Illuminated Mushrooms.

## v1.1.0.1:
###### Changes
- Updated the Kirin's sitting texture.

## v1.1:
###### Additions
- A new status message appears when the Kirin arrives.
  - "The Kirin's aura enriches your world."
  - Hardmode herbs/mushrooms will begin spawning.
- Added a new Permadeath mode that is enabled in the config.
  - Off by default.
  - If the Kirin dies while this is enabled then a new status message will appear and Hardmode plants will stop spawning.
  - She will not respawn even if Permadeath mode is turned off. If you want her back you have to make a new non-permadeath world.
- Added 3 leaf rings around the healing spark.
  - The outermost one gives players and town npcs the Kirin's Blessing buff.
  - The middle on lights enemies on fire.
  - The innermost one inflicts Holy Inferno on enemies.
- Added 9 new hardmode herbs and mushrooms.
  - They begin spawning when the Kirin arrives.
  - They will stop spawning if the Kirin dies and Permadeath is enabled.
  - Their respective planter boxes have also been added.
  - The Kirin starts selling them if you give one to her.
- Added a new accessory: Nature's Shield!
  - It summons a storm of leaves to defend you when you are hit.
  - It has an equip texture!
  - Obtained by combining all pre-hardmode herbs with a Jungle Rose at a workbench.
- Added 12 new potions and a new flask.
  - Eye-Color Change Potion randomizes your eye color.
  - Flask of Holy Flames makes melee attacks inflict Holy Inferno.
  - Glowing Potion is a throwable potion that makes things glow.
  - Illuminator Potion illuminates projectiles.
  - Iron Defense Potion makes defense 5% more effective.
  - Lead Feet Potion makes you fall faster in liquids.
  - Leaping Potion allows you to jump higher.
  - Life Boost Potion increases your max life by 25.
  - Life Steal Potion makes attacks have a chance to restore health.
  - Midnight Potion increases all stats during the night.
  - Pure Sight Potion allows you to see Corruption/Crimson tiles.
  - Purifying Potion clears all debuffs.
  - Saving Potion halves all mana costs.
  - Sunfury Potion increases all stats in daytime.
- 16 new Kirin dialogue options.
- Support for Census - Town NPC Checklist.

###### Changes
- Decreased the distance that the Kirin buffs you.
- The Kirin's gores won't appear unless Permadeath is enabled.
  - She will instead teleport away with a status message.
  - Hardmode plants will spawn half as often.
- Significantly decreased the chance that leaves will drop from the Kirin and her vanity set.
- The Kirin sells only herbs and mushrooms instead of potions.
  - Healing potions are still sold by her.
- Flowers can grow where the Kirin walks.
  - Only works if she is above 50% health.
  - Can be turned off in the config.
- Replaced the Bottle of Vitality with the Vitality Potion.
- Gilded Hearts Potion is crafted instead of bought
- Potions are no longer placeable.
- The Kirin's chat options have pages.
- Merged the Clientside and Serverside configs.

###### Bugs
- Fixed a bug that made the player's hands invisible if Rin's vanity set was worn.

## v1.0.2:
###### Additions
- Bottle of Vitality.
  - Makes healing items restore 25% more life.
  - Placeable.
  - Bought from the Kirin for 2 gold on a blood moon.
- 6 new Kirin dialogue quotes.

###### Changes
- The Kirin drops leaves sometimes when moving.
  - Leaf color depends on the biome she is in.
  - She can also drop leaves when she is hurt.
- Gilded Hearts Potion is now placeable.
- The player drops leaves sometimes when moving with Rin's vanity set equipped.
  - The type depends on the biome you are in.
  - Toggleable with the config.
- Removed the Kirin's ambient petal trail.

###### Bugs
- Fixed the Gilded Hearts Potion's description. 

## v1.0.1.2:
###### Bugs
- Fixed a bug that caused the Kirin's light aura to be green.

## v1.0.1.1:
###### Additions
- Created a .lang file.

###### Changes
- Changed the mod's config.

###### Bugs
- Fixed a bug where the Gilded Hearts potion gave Bleeding.

## v1.0.1:
###### Additions
- 7 new Kirin dialogue quotes.

###### Changes
- The Kirin's max health was decreased from 850 to 750.
- Price of the Gilded Hearts Potion was decreased from 4 gold to 3 gold 50 silver.
- The Kirin will now heal herself.
  - She will only heal herself if her spark is not active and 5 seconds have elapsed since she took damage.
  - Heals by 15 health every 2.5 seconds.

###### Bugs
- Kirin's spark now blesses and heals town NPCs.

## v1.0.0.1: 
###### Changes
- Changed the mod's description a bit.

## v1.0: 
###### Additions
- Added the Kirin town NPC.
  - A new npc that is a combination of the Nurse and the Dryad.
  - Sells items that affect your health.
- Added the Gilded Hearts Potion.
  - Makes hearts gold and heal 50 life instead of 20.

___