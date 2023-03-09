# Usage Instructions
* GG_updateConvenientEffects 
	- Find this macro inside the GG Macros folder, execute it to create/update the relevant Convenient Effects used by this module. Note that if you already have an effect by the same name, it will be overwritten by mine.

# Current Contents of the various Compendiums
## Garhi's Grotto - Journals
This compendium contains journal entries, specifically those linked to by the Character Paths and Awakened Weapons.
## Garhi's Grotto - Creatures
This compendium holds actors meant to be manually deployed for use in testing or play.
### Testing Dummies 
Contains a few training dummy creatures configured with various effects to make testing out items, spells, and features easier.

## Garhi's Grotto - Actor Blueprints
This compendium holds blueprints for actors meant to be utilized by other scripts, not really intended to be directly imported and used.
### Invulnerable Summons
These actors are all flagged Invulnerable to Damage and Conditions
* **Spiritual Weapon** - A Medium sized Token with no meaningful effects or attacks unless spawned by the matching spell in the Garhi's Grotto - Spells Compendium.

## Garhi's Grotto - Inventory Items
This compendium holds inventory items: Weapons, Equipment, Loot, etc.
* **Boots of Elvenkind** - Grants advantage on stealth skill checks. Technically in 5e these are only supposed to apply to checks to *move silently* and not checks to *hide* (the cloak is for those), but I've yet to run across a DM that actually wants to make and track that distinction.
* **Cloak of Displacement** - Applies the *Displacement* Convenient Effect to the wearer at the start of each turn in combat.
* **Elemental Essence Shard (Fire)** – On use applies an effect to the target that deals 2d10 fire damage at the start of its next turn.
* **Gloves of Thievery** - Applies a +5 bonus to the Sleight of Hand skill. *Note:* You will need to apply the bonus to the thieves tool item manually, as there's no way for specific tools to be granted bonuses by active effects.
* **Iron Bands of Bilarro** - Ranged attack roll the apply the Restrained condition.
* **Periapt of Proof against Poison** - Grants Immunity to Poison Damage and the Poisoned condition.
* **Potent Poison** - Crafted by the Tasha's Poisoner feat. Con save vs. Flat DC 14 for 2d8 Poison Damage and the Poisoned condition for 1 round.
* **Sentinel Shield +1** - Provides a +3 total AC bonus and grants Advantage to both Initiative and Perception checks.
* **Shadowfell Shard** - When used prompts the user to select an ability score, then applies an effect to the target imposing disadvantage on both ability checks and saving throws of the chosen ability until the end of the user's next turn.
* **Stone of Good Luck** - Grants a +1 bonus to all ability checks and saving throws.

## Garhi's Grotto - Spells
This compendium holds spells
### Cantrips
* **Booming Blade** - Applies a buff to the user, causing their next melee weapon attack to deal increased damage. On a hit, applies an effect to the target causing them to take damage if they move before it wears off.
* **Green-Flame Blade** - Applies a buff to the user, causing their next melee weapon attack to deal increased damage. On a hit, prompts the user to select a target to deal the secondary splash damage to.
* **Light** - Properly sets the target as emitting light.
	- ***Note:*** This is not coded as a Saving Throw because it's far more often that you cast it on a willing target than an unwilling one.
* **Sword Burst** - Force targets all creatures within range before prompting for saves and rolling damage.
* **Toll the Dead** - Dynamically changes damage based on whether the target is at full hitpoints or not.
* **Word of Radiance** - Prompts the user to select targets within range before prompting for saves and rolling damage.
### 1st Level
* **Absorb Elements** - Prompts the user to select which type of damage is being absorbed, and then applies two effects. The first grants resistance until the start of their next turn. The second applies bonus elemental damage to the first melee weapon hit before the end of their next turn.
* **Bless** - Prompts the user to select targets, allowing the correct amount based on spell level. Then sets those targets active before finishing the cast and applying the effect.
* **Hex** - Does several things to automate this spell.
	- Prompts the user on initial cast to select which ability they are cursing.
	- Applies the appropriate effect to the selected target.
	- Creates and adds a new feature called "Transfer Hex" to the user's character sheet.
		- ***Note:*** There is no checking for whether the initial target is still alive or not when using Transfer Hex.
	- Applies a damage bonus macro that will automatically roll and add hex damage to any attack roll made against the cursed target.
### 2nd Level
* **Aid** - Applies an effect which increases maximum hit points and then heals for the same amount.
* **Spiritual Weapon** - Does several things to automate this spell.
	- ***Note:*** Manual tweaking possible. The image path for the actor portrait and the token art are defined at the top of the Item Macro for the spell.
	- Creates an actor based on the Spiritual Weapon blueprint, with an altered name based on the caster.
	- Summons that actor in to the world as a token where the user places it.
	- Adds a weapon type item to the caster's character sheet configured based on the level of the spell.
	- Adds an effect to the caster representing the duration of the summon. When this effect is removed, everything else is cleaned up. The weapon is removed from the character sheet, the token is deleted, and the actor is deleted from the side bar.
### 3rd Level
* **Aura of Vitality** - Does two things to automate this spell.
	- Adds an effect to the caster as a duration tracker.
	- Adds a new innate spell, "Aura of Vitality Pulse" to the caster's character sheet with 10 charges. When the effect expires, this spell is removed.
* **Spirit Guardians** - Does two things to automate this spell
	- Adds an aura effect to the caster that forces hostile creatures starting their turn inside to do a saving throw against radiant damage.
	- Adds a new innate spell, "Spirit Guardians Pulse" to the caster's character sheet. This is meant to be manually rolled to cover the case of creatures moving in to the aura for the first time on a turn.
## Garhi's Grotto - Features
Class Features, Racial Features, Feats, basically anything that isn't a Spell or an Inventory Item.
### Class Features
* **Bladesong** - Applies a buff granting increases to AC, Walk Speed, Concentration Saves, and Advantage on Acrobatics checks.
* **Channel Divinity: Twilight Sanctuary** - Applies an aura effect that grants temporary hit points to allies ending their turn inside of it. If an ally is afflicted by the Convenient Effects Charm or Fear Conditions, they are instead prompted for whether to end the effect or take the healing. Technically it should be the cleric making this decision but I don't see the value of making it function like that that when every table I've ever played at the Cleric would just ask the player what they want.
	- ***Note: Manual Editing Required*** - This item must be edited to point at the correct resource to consume for Channel Divinity.
* **Emboldening Bond** - Prompts the caster to select targets within range, then applies the *Emboldening Bond* Convenient Effect to them.
* **Evasion** - Flags the user as a SuperSaver for Dexterity Saving Throws.
* **Fighting Spirit** - Grants advantage to all attacks made before the end of the turn on which it's used. Also applies a scaling value of temporary hit points.
* **Rage** - Applies the Rage effect to the user, dynamically adjusted based on what other class features are found present on the actor. The name of these features must be exactly the same as expected.
	- 'Totem Spirit: Bear' - Applies Damage Resistance to all non physical types except psychic.
	- 'Totem Spirit: Elk' - Grants +15 to walking speed.
	- 'Totem Spirit: Venomfang' - Applies a damage bonus macro that triggers on the first successful weapon attack each turn.
	- 'Totem Spirit: Wolf' - Applied as it's own effect called 'Wolf Spirit Rage', radiates an aura that grants advantage on melee attacks against nearby enemies to your allies.
	- 'Persistent Rage' - Removes the duration of the Rage turning it in to a passive effect until manually disabled or removed.
* **Rakish Audacity** - Provides an initiative bonus equal to your charisma modifier. Presence of this feature augments the way the Sneak Attack feature works by enabling an additional check to see if no other tokens are within 5 feet of you.
* **Reckless Attack** - Applies 2 effects on use.
	- Grants advantage on all strength based attack rolls until the end of the turn.
	- Grants advantage on all *incoming* attack rolls until the start of your next turn.
* **Sneak Attack** - Determines if an attack is valid to apply Sneak Attack damage to, and then prompts the user whether to use it or not. By enabling the second effect (Sneak Attack (Auto)), the user isn't prompted and instead Sneak Attack is applied on the first valid attack made during the turn.
	- ***Note:*** - Manual tweaking possible. By setting a weapon's Activation Condition field to "Always Sneak", the Sneak Attack feature will always allow sneak attack damage for attacks made with that weapon if the attack doesn't have disadvantage. It will still only apply once per turn.
	- ***Note:*** - If the user has no intention of ever using the Auto sneak feature. I recommend deleting that effect from the feature entirely to save processing overhead. Similarly, if the user intends to always use the auto feature, I recommend combining the two effects in to one for the same reason.
* **Steady Aim** - Applies two effects
	- Grants advantage to the next attack roll made before the end of the turn.
	- Sets all speeds to 0 until the end of the turn.
### Feats
* **Crossbow Expert/Gunner** - Applies a passive effect that causes the user to ignore disadvantage on ranged attacks imposed by creatures within 5 feet.
	- ***Note:*** If you don't use the midi setting to impose disadvantage based on nearby creatures, this effect is entirely unnecessary and I recommend deleting it from the feature to save processing overhead.
* **Great Weapon Master** - Applies an effect granting a -5 Penalty to Attack and a +10 Bonus to Damage to the next melee attack made. 
	- ***Note:*** The user will need to activate this before each attack they want to apply it to, it's not a toggle.
	- ***Note:*** This feature doesn't do any validation as to whether the attack you are making is with a heavy two-handed weapon. It will apply to the first item rolled with the "Melee Weapon Attack" action type.
* **Piercer** - Automatically rolls an additional damage die of Piercing damage on a critical hit. Also prompts the user to re-roll their lowest die of Piercing damage once per turn.
	- ***Note*** In order to be properly picked up by the code, any dice that aren't part of a damage expression with an explicit type, such as active effects that grant additional damage dice, *MUST* have an in-line damage type of 'piercing' or 'Piercing'; +2d6[Piercing] would get picked up and those two dice would be eligible for rerolling but just +2d6 would not.
	- ***Note*** Manual tweaking possible. By default, the prompt shows all dice that rolled less than 90% of their maximum. This is easily tweaked by editing the ItemMacro and changing the damageLossThreshold. This threshold is a percentage, so a setting of 0.5 would prompt for any d6 that rolled a 3 or lower, or a d12 that rolled a 6 or lower.
* **Sharpshooter** - Similar to Great Weapon Master, but also has a passive effect that ignores the disadvantage from utilizing long range and the ac bonus granted by cover as calculated by the Levels module.
	- ***Note*** - If you don't use at least one of the Midi feature that imposes disadvantage based on range or the Levels module to calculate and apply cover then the passive effect is entirely pointless and I recommend deleting it from the feature entirely to save processing overhead.
* **Spell Sniper** - Applies a passive effect that ignores the cover bonuses calculated by the Levels module.
	- ***Note*** - Just like with Sharpshooter, if you don't use these features I recommend deleting this effect.
* **War Caster** - Grants advantage on concentration checks rolled by Midi's concentration automation.

### Other Features

### Racial Features
* **Astral Trance** - Prompts the user to select 1 weapon/tool proficiency and 1 skill they don't already have, then applies an effect granting those proficiencies. By default, this effect will persist until the user uses this ability again. There is an option in the module settings to instead give this effect a special expiration of 'On Long Rest'. Changing this option won't change any effects that are already active.
* **Blessing of the Raven Queen** - Teleports the user using Automated Animations, then applies a Resistance to all damage effect until the start of the user's next turn.
	* ***Note:*** This feature doesn't verify that the character is level 3 or higher before applying the resistance effect.
* **Starlight Step** - Teleports the user using Automated Animations.
* **Trance** - As per Astral Trance, but prompts for 2 Weapon/Tool proficiencies.