Wands are the core of magic casting in the Ethermist mod. Wands are built up of 2 segments (which you can find more details on in their respective sections): a handle, that controls simple stat buffs like extra damage, cooldown, or durability, and an orb, which determines the wand's special effect, like a poison orb making a poison wand. 

Any orb can be combined with any handle. A wand will display its associated orb in its texture, and the color of the handle displays what the handle is.

# **Crafting**

There are a few different things you can do with wands when it comes to crafting. Handles and crafted wands can be dyed in a crafting table, and you use a Wandforging Table to both craft wands and swap wand parts with each other. An anvil, as with vanilla, can be used to combine wands of similar types with each other. Currently, 2 wands of different types cannot be combined on their own, but if you change the orb (type) of one of the wands to match the other in a Wandforging table, you can then combine them in an anvil.


## Wandforging Table

The Wandforging Table is crafted with any planks and 2 amethyst shards, similar to how a smithing table is crafted. It is how you both obtain wands, as well as swap handles and orbs out of preexisting wands. It has 2 input slots, with either one accepting a wand, a handle, or an orb (or whatever the recipe accepts, like the Heavy Wand takes a Heavy Core as an "orb"). The general purpose of this crafting bench is to allow you to swap out parts of your wand without the stress of losing enchantments - since spells are enchantment driven, it would be annoying to have to rebuild the wand from the ground up every time you got a new orb. The behaviour of the table/recipe depends on what you put in:

- **Orb + Orb** and **Handle + Handle** don't do anything, as probably expected. They craft into nothing. **Wand + Wand** is done in an anvil, and as such has no interactions in the wandforging table. 

- **Orb + Handle** is how you will craft a wand from scratch. Assuming a combo exists, putting a handle and an orb in the table will result in a wand with those parts. For example: a Diamond Handle and a Poison Orb will result in a Diamond Poison Wand - a Poison Wand with a diamond handle.

- **Orb + Wand** allows you to swap out the orb of a preexisting wand. This functions similarly to a smithing table - all parts of the wand, including enchantments, dye color, and current handle are then applied to a new wand with that orb type. For example: a Dull Wand with Unbreaking III and a Flame Orb will result in a Flame Wand with Unbreaking III.

- **Wand + Handle** functions the same way **Orb + Wand** does, except the wand type stays the same, and the handle is what gets changed. For example: a Lapis Dull Wand and a Golden Handle will make a Golden Dull Wand.

Note that any of these combinations can be put in the table in any order - a Wand and an Orb will function the same as an Orb and a Wand.


## Dying Wands

For the purpose of both differentiating your wands, as well as just general aesthetics, you are able to dye the wooden part of any wand or wand handle. Dying works the same as leather, dyes can be mixed and matched to create colors outside the normal dyes. You can remove all dyes from a wand simply by right clicking a cauldron with water in it while holding a wand, just like vanilla.

To dye a wand, just put the wand and any number of dyes in a crafting table. Enchantments and other data will be saved when dying wands.

A couple notes:
- There is a config option to disable the enchantment tint on wands, to make handle dye colors more obvious. Enchantment tints are enabled by default, but it could help to disable them if you are having a hard time differentiating wands.
- Dyes will be saved in crafting, like changing wand handles or orbs in a wandforging table.

# Orbs

Orbs define the "special function" of the wand. This is usually represented as some effect on hit, and are often things like applying a potion effect. The orb also determines the "base stats" of a wand, before handle math is applied. As such, rarer and harder to obtain orbs, when combined with a handle or wand, will give better stats.


## Orb Types

These are the default orbs included in my mod. Any orbs added by external mods will not show up here.

Certain wand handles can buff the special effects of wands - the relevant stats will be displayed as default/buffed, when applicable.

### Dull Orb
- No special effects.
- Found in Dungeons and the Stronghold, as well as in common chests in the Ethermist.
This orb is the easiest to obtain, and can be considered the "default" wand.

### Flame Orb
- Ignites hit entities for 10/20 seconds.
- Found in Nether Fortresses and Bastions.

### Poison Orb
- Applies Poison III to hit entities for 5/10 seconds.
- Found in Jungle Temples, Mineshafts, and can be dropped by Cave Spiders.

### Levitation Orb
- Applies Levitation I to hit enemies for 5/7.5 seconds.
- Found in End Cities.

### Wither Orb
- Applies Wither II to hit entities for 5/10 seconds.
- Not currently obtainable.

### Witch Orb
- Has a chance to apply Regeneration I/II for 2/4 seconds, Fire Resistance for 5/10 seconds, **or** Speed I/II for 3/6 seconds to the caster. If the caster is in water, they have an additional 50% chance to also get Water Breathing for 5/20 seconds. Hit entities have a chance to get Slowness I/II for 3/6 seconds, Weakness I for 4/8 seconds, **or** Poison I for 4/8 seconds.
- Found in Pillager Outposts, and can be dropped by Witches.

### Heavy Core (Vanilla Item)
- Wand now functions identically to a vanilla mace.
- Found in Trial Chamber vaults opened with an Ominous Vault Key.

### Frozen Orb
- Wand applies freezing ticks (like from powdered snow) to the target for 3/6 seconds.
- Found in Igloos.

### Glass Orb
- Wand damage is greatly increased, but wand durability is extremely low.
- Crafted.

### Glimmerbug Orb
- Hitting an entity with a projectile will spawn a friendly Glimmerbug to fight for you. The Glimmerbug exists for either 4x the cooldown of the wand, or for 3 seconds, whichever is larger. If a buff handle is applied, summoned Glimmerbugs will gain Resistance I, Strength I, and Regeneration I for their entire lifespan.
- Dropped from the Glimmerbug Queen, or found in chests in the Glimmerbug Cave.

# Handles

Handles will apply one or both of two things: a stat bonus and/or whether or not the handle buffs special effects of the wand. Most handles will apply a modifier to any one of the wands stats, be it damage, durability, or cooldown. Current implemented handles only apply one positive modifier, but it is not unreasonable that a handle could buff multiple, be a straight nerf, or buff one stat and nerf another. Buff Effect handles make the wand's special effect (defined by the orb, like a Poison Wand poisoning enemies) stronger in some way, unique to the orb.


## Handle Types

These are the default handles included in my mod. All handles can be crafted, although some may appear as loot. 

### Wooden Wand Handle
- No changes.
Can be considered the "default" handle, and is the easiest to craft.

### Golden Handle
- +3 Damage.