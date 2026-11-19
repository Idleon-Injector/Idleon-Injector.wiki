# Idleon Injector cheats

Here are the cheats and commands for the injector. You'll find what they do and how to tweak them in your `config`.

---

## Basic utility commands

- **`cheats`**: Lists all available commands in the console.
- **`search <type> <query>`**: Searches for IDs or names in game data.
      <details>
      <summary>Search types</summary>
      <ul>
      <li><code>item</code>: IDs and names for every item.</li>
      <li><code>monster</code>: IDs and names for every monster.</li>
      <li><code>talent</code>: Talent order, ID, and icon name.</li>
      <li><code>smith</code>: Smithing recipes that match item name searches.</li>
      </ul>
      </details>

- **`list <type> [filter]`**: Prints game data in the console.
      <details>
      <summary>List types</summary>
      <ul>
      <li><code>item</code>: IDs and names for every item.</li>
      <li><code>bundle</code>: All gem shop bundles.</li>
      <li><code>missing_bundle</code>: Bundles you haven't bought yet.</li>
      <li><code>monster</code>: Stats and IDs for every mob.</li>
      <li><code>card</code>: All collectible cards and their effects.</li>
      <li><code>class</code>: Class IDs and promotion paths.</li>
      <li><code>quest</code>: NPC quest lines and requirements.</li>
      <li><code>map</code>: Map IDs, names, and AFK targets.</li>
      <li><code>talent</code>: All talent IDs and icon names.</li>
      <li><code>ability</code>: Only talents that are active abilities.</li>
      <li><code>companion</code>: Every pet and its bonuses.</li>
      <li><code>smith</code>: All crafting recipes by tab.</li>
      <li><code>chips</code>: Lab chip IDs and descriptions.</li>
      <li><code>jargems</code>: Jar gem IDs and descriptions.</li>
      <li><code>eventshop</code>: Details on all event shop items.</li>
      <li><code>gga</code>: Lists every game attribute key available.</li>
      <li><code>nans</code>: Scans your save for corrupted (NaN) values.</li>
      </ul>
      </details>

- **`drop <itemID> [amount]`**: Drops an item on the ground.
- **`spawn <monsterID> [amount]`**: Spawns a monster on your current map.
- **`buy <bundleID>`**: Purchases gem shop bundles for free.
- **`bulk <type> [amount]`**: Drops a collection of items based on type.
- **`nomore <regex>`**: Prevents specific items from dropping from monsters.
- **`multiplestacks <name> <amount>`**: Sets how many stacks of an item to keep in chest.
- **`qnty <inv|chest> <value>`**: Sets the quantity of the first inventory or chest slot.
- **`jackpot`**: Triggers an arcade jackpot instantly.
- **`daily`**: Resets daily shop limits.
- **`noob [hp]`**: Sets your current character's HP (default 0).
- **`cloudz`**: Blocks cloud saving.
- **`chromedebug`**: Opens a Chrome debug console.
- **`update`**: Checks for updates and installs the latest version.
- **`keychain <stat>`**: Generates keychains with double max stats.
- **`upstones <rng|use|misc>`**: Upgrade stone cheats for success rate, slot use, and mystery stone targeting.

---

## Unlock commands

- **`unlock`**: Root command for unlock cheats.
- **`unlock portals`**: Sets portal kill requirements to 0.
- **`unlock divinitypearl`**: Removes the level 50 cap on Divinity Pearls.
- **`unlock presets`**: Lets you swap presets outside of towns.
- **`unlock quickref`**: Lets you use the Quick Ref anywhere.
- **`unlock teleports`**: Makes town teleports free.
- **`unlock tickets`**: Free Colosseum tickets.
- **`unlock silvpen`**: Free Silver Pens.
- **`unlock obolfrag`**: Free fragments for rerolling obols.
- **`unlock rifts`**: Unlocks Rift portals instantly.
- **`unlock revive`**: No limit on character revives.
- **`unlock islands`**: Unlocks the fishing islands.
- **`unlock eventshop`**: Unlocks everything in the event shop.
- **`unlock achievements`**: Triggers every Steam achievement.
- **`unlock storagecrafting`**: Unlocks anvil crafting from storage for every recipe.
- **`unlock questsall`**: Marks every quest in the game as finished.
- **`unlock construct`**: Unlocks all towers in World 3 construction.
- **`unlock bg`**: Unlocks all game backgrounds.

---

## World specific cheats

### World 1

- **`w1`**: Root command for World 1 cheats.
- **`w1 anvil`**: Free and instant anvil production.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w1.anvil.productionspeed</code> : Anvil: Item production speed.</li>
      </ul>
      </details>

- **`w1 forge`**: Speed and capacity multipliers for the forge.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w1.forge.speed</code> : Forge: Bar processing speed.</li>
      <li><code>w1.forge.capacity</code> : Forge: Ore capacity.</li>
      </ul>
      </details>

- **`w1 stampcost`**: Cheaper stamps.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w1.stampcost</code> : Stamps: Upgrade costs. (lower is better).</li>
      </ul>
      </details>

- **`w1 smith`**: Makes smithing recipes cost 0 materials.
- **`w1 companion`**: Unlocks all companions.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w1.companion.companions</code> : Comma-separated list of companion IDs to enable (e.g., '0,1,2'). Leave empty for all.</li>
      <li><code>w1.companion.current</code> : Active companion ID (e.g., '11' for Glunko).</li>
      </ul>
      </details>

- **`w1 owl`**: Cheats for the owl minigame (feathers, costs, bonuses).
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w1.owl.OwlCost</code> : Owl: Upgrade costs. (lower is better).</li>
      <li><code>w1.owl.OwlFeatherRate</code> : Owl: Feather gain rate.</li>
      <li><code>w1.owl.OwlBonuses</code> : Owl: All owl-related bonuses.</li>
      <li><code>w1.owl.OwlFeatherShinyGe</code> : Owl: Shiny feather generation (unknown effect).</li>
      </ul>
      </details>

### World 2

- **`w2`**: Root command for World 2 cheats.
- **`w2 alchemy`**: Multipliers for speed, cost, and discovery chance.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w2.alchemy.BubbleBonus</code> : Alchemy: All bubble effects.</li>
      <li><code>w2.alchemy.CauldronCosts</code> : Alchemy: Bubble upgrade costs.</li>
      <li><code>w2.alchemy.ResearchSpeed</code> : Alchemy: Brewing speed.</li>
      <li><code>w2.alchemy.VialCosts</code> : Alchemy: Vial costs. (lower is better).</li>
      <li><code>w2.alchemy.VialBonus</code> : Alchemy: Vial effects.</li>
      <li><code>w2.alchemy.PctChanceNewBubble</code> : Alchemy: New bubble discovery chance.</li>
      <li><code>w2.alchemy.CauldronLvsBrewREQ</code> : Alchemy: Cauldron level requirements. (lower is better).</li>
      <li><code>w2.alchemy.LiquidCap</code> : Alchemy: Liquid storage capacity.</li>
      <li><code>w2.alchemy.LiquidHRrate</code> : Alchemy: Liquid generation speed.</li>
      <li><code>w2.alchemy.sigilspeed</code> : Alchemy: Sigil research speed.</li>
      </ul>
      </details>

- **`w2 sigilspeed`**: Fast sigil research.
- **`w2 vialrng`**: Vials always unlock if you roll at least a 1.
- **`w2 vialattempt`**: Unlimited daily vial rolls.
- **`w2 boss`**: No limit on boss attempts.
- **`w2 roo`**: Cheats for the roo minigame.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w2.roo.RooCost</code> : Roo: Upgrade costs. (lower is better).</li>
      <li><code>w2.roo.RooShinyMulti</code> : Roo: Shiny catch rates.</li>
      <li><code>w2.roo.RooCatchRate</code> : Roo: Standard catch rates.</li>
      <li><code>w2.roo.RooCatchREQ</code> : Roo: Catch requirements. (lower is better).</li>
      <li><code>w2.roo.RooCatchFishQTY</code> : Roo: Quantity of fish caught.</li>
      <li><code>w2.roo.RooCatchRate_S</code> : Roo: Shiny catch rates.</li>
      <li><code>w2.roo.RooCatchREQ_S</code> : Roo: Shiny catch requirements. (lower is better).</li>
      <li><code>w2.roo.RooCatchRate_T</code> : Roo: Tar pit catch rates.</li>
      <li><code>w2.roo.RooCatchREQ_T</code> : Roo: Tar pit catch requirements. (lower is better).</li>
      </ul>
      </details>

- **`w2 killroyreset`**: Resets your weekly Killroy progress.

### World 3

- **`w3`**: Root command for World 3 cheats.
- **`w3 mobdeath`**: Tower defense mobs die as soon as they spawn.
- **`w3 towerdamage`**: Boosts your tower damage.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w3.towerdamage</code> : Tower Defense: Tower damage.</li>
      </ul>
      </details>

- **`w3 flagreq`**: Construction flags take 0 time.
- **`w3 freebuildings`**: No materials needed for towers or buildings.
- **`w3 instabuild`**: Buildings finish immediately.
- **`w3 booktime`**: Check out a talent book every second.
- **`w3 totalflags`**: Gives you 10 flags.
- **`w3 buildspd`**: Big construction speed boost.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w3.buildspd</code> : Construction: Building speed.</li>
      </ul>
      </details>

- **`w3 saltlick`**: Free upgrades for the Salt Lick.
- **`w3 refinery`**: Free refinery cycles.
- **`w3 refineryspeed`**: Faster refinery timers.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w3.refineryspeed</code> : Refinery: Cycle speed. Don't go below 1! (lower is better).</li>
      </ul>
      </details>

- **`w3 trapping`**: Traps finish much faster.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w3.trapping</code> : Trapping: Trap timer speed.</li>
      </ul>
      </details>

- **`w3 book`**: Talent books are always max level.
- **`w3 prayer`**: Prayers have no negative curses.
- **`w3 worshipspeed`**: Faster charge gain.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w3.WorshipSpeed</code> : Worship: Charge generation speed.</li>
      </ul>
      </details>

- **`w3 freeworship`**: Prayers cost no charge.
- **`w3 globalshrines`**: Shrines work and gain XP on every map.
- **`w3 instantdreams`**: Equinox Dream bar fills instantly.
- **`w3 bettercog`**: Better odds for good construction cogs.
- **`w3 jeweledcogs`**: Unlimited jeweled cog draws.

### World 4

- **`w4`**: Root command for World 4 cheats.
- **`w4 battleslots`**: Unlocks all pet battle slots.
- **`w4 eggcap`**: Unlocks all egg slots.
- **`w4 fenceyard`**: Unlocks all fenceyard slots.
- **`w4 petchance`**: Adjusts hatch odds for new pets.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.petchance</code> : Breeding: New pet discovery chance.</li>
      </ul>
      </details>

- **`w4 genes`**: Free gene upgrades.
- **`w4 fasteggs`**: Faster egg incubation.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.fasteggs</code> : Breeding: Egg incubation speed. (lower is better).</li>
      </ul>
      </details>

- **`w4 fastforaging`**: Faster spice collection.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.fastforaging</code> : Cooking: Foraging speed.</li>
      </ul>
      </details>

- **`w4 spiceclaim`**: Unlimited daily spice claims.
- **`w4 petupgrades`**: Cheaper pet upgrades.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.petupgrades</code> : Breeding: Pet upgrade costs. (lower is better).</li>
      </ul>
      </details>

- **`w4 petrng`**: Pets hatch with near-perfect stats.
- **`w4 superpets`**: Makes your pets invincible and extremely strong.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.superpets.BlockChance</code> : Pet Arena: Block chance when attacked.</li>
      <li><code>w4.superpets.TotalDMG</code> : Pet Arena: Total pet damage.</li>
      </ul>
      </details>

- **`w4 labpx`**: Much longer Lab connection range.
- **`w4 mealspeed`**: Faster meal cooking and discovery.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.mealspeed</code> : Cooking: Meal preparation speed. (lower is better).</li>
      <li><code>w4.recipespeed</code> : Cooking: Recipe research speed. (lower is better).</li>
      </ul>
      </details>

- **`w4 recipespeed`**: Faster recipe research speed.
- **`w4 luckychef`**: Higher chance to discover new recipes.

- **`w4 kitchensdiscount`**: Cheaper kitchens and plates.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.kitchensdiscount</code> : Cooking: Kitchen and spice costs. (lower is better).</li>
      <li><code>w4.platesdiscount</code> : Cooking: Plate upgrade costs. (lower is better).</li>
      </ul>
      </details>

- **`w4 platesdiscount`**: Cheaper dinner plate upgrades.

- **`w4 arena`**: Unlimited pet arena runs.
- **`w4 mainframe`**: Enables specific Lab mainframe bonuses.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.mainframe.[0-117]</code> : Lab Mainframe: Various bonuses (Printer, Refinery, Damage, etc.).</li>
      </ul>
      </details>

- **`w4 chipbonuses`**: Customizes lab chip effects.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.chipbonuses.*</code> : Lab Chip: Various bonuses (Respawn, Multikill, Damage, etc.).</li>
      </ul>
      </details>

- **`w4 meals`**: Sets meal levels directly.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w4.meals.*</code> : Cooking: Individual meal level overrides.</li>
      </ul>
      </details>

- **`w4 ribbon <1-20>`**: Adds a ribbon level (1-20) to storage.
- **`w4 chips <chipname|all> <amount>`**: Adds lab chips to storage.

### World 5

- **`w5`**: Root command for World 5 cheats.
- **`w5 sailing`**: Cheats for distance, chests, and artifacts.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w5.sailing.IslandDistance</code> : Sailing: Island distance (lower is closer).</li>
      <li><code>w5.sailing.MaxChests</code> : Sailing: Maximum chest limit (Warning: too high may break cloud saves).</li>
      <li><code>w5.sailing.RareTreasureChance</code> : Sailing: Rare treasure find chance.</li>
      <li><code>w5.sailing.Minimumtraveltime</code> : Sailing: Minimum travel time in minutes. (lower is better).</li>
      <li><code>w5.sailing.BoatUpgCostQty</code> : Sailing: Loot quantity for upgrades. (lower is better).</li>
      <li><code>w5.sailing.BoatValue</code> : Sailing: Loot quantity gained from boats.</li>
      <li><code>w5.sailing.BoatSpeed</code> : Sailing: Boat travel speed.</li>
      <li><code>w5.sailing.CloudDiscoverBonus</code> : Sailing: Cloud discovery bonuses.</li>
      <li><code>w5.sailing.ArtifactRarity</code> : Sailing: Artifact discovery chance. (lower is better).</li>
      <li><code>w5.sailing.AncientChances</code> : Sailing: Ancient artifact chance. (lower is better).</li>
      <li><code>w5.sailing.EldritchChances</code> : Sailing: Eldritch artifact chance. (lower is better).</li>
      <li><code>w5.sailing.SovereignChances</code> : Sailing: Sovereign artifact chance. (lower is better).</li>
      <li><code>w5.sailing.OmnipotentChances</code> : Sailing: Omnipotent artifact chance. (lower is better).</li>
      <li><code>w5.sailing.NewCaptBoatSlot</code> : Sailing: Cost for unlocking new boat and captain slots. (lower is better).</li>
      <li><code>w5.sailing.BuyCaptainCost</code> : Sailing: Cost for hiring new captains. (lower is better).</li>
      <li><code>w5.sailing.ArtifactBonus</code> : Sailing: All artifact-provided bonuses.</li>
      <li><code>w5.sailing.TranscendentChances</code> : Sailing: Transcendent chance (is lower is better).</li>
      </ul>
      </details>

- **`w5 endercaptains`**: 100% chance for Ender Captains.
- **`w5 gaming`**: Controls sprout capacity, growth, and snail values.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w5.gaming.FertilizerUpgCosts</code> : Gaming: Fertilizer upgrade costs. (lower is better).</li>
      <li><code>w5.gaming.SproutCapacity</code> : Gaming: Max sprout slots.</li>
      <li><code>w5.gaming.MutateUpgCosts</code> : Gaming: Mutation upgrade costs. (lower is better).</li>
      <li><code>w5.gaming.LogBookBitBonus</code> : Gaming: Bit bonuses from the logbook.</li>
      <li><code>w5.gaming.GamingExpPCT</code> : Gaming: Gaming XP gain percentage.</li>
      <li><code>w5.gaming.NewMutantChanceDEC</code> : Gaming: Decimal new mutant chance (1 = guaranteed).</li>
      <li><code>w5.gaming.SproutGrowthTime</code> : Gaming: Sprout growth speed. (lower is better).</li>
      <li><code>w5.gaming.SaveSprinkler</code> : Gaming: Chance to save water when using sprinkler.</li>
      <li><code>w5.gaming.ImportItemCOST</code> : Gaming: Import item costs. (lower is better).</li>
      <li><code>w5.gaming.AcornShopCost</code> : Gaming: Acorn shop upgrade costs. (lower is better).</li>
      <li><code>w5.gaming.BoxCost</code> : Gaming: New box costs. (lower is better).</li>
      <li><code>w5.gaming.SnailStuff</code> : Gaming: Snail logic (0: upgrade chance, 1: reset chance, 2: bit multi).</li>
      <li><code>w5.gaming.SnailMail</code> : Gaming: Enable/disable Snail Mail automation.</li>
      <li><code>w5.gaming.PaletteLuck</code> : Gaming: Palette-related luck.</li>
      <li><code>w5.gaming.PaletteBonus</code> : Gaming: Palette-related bonuses.</li>
      <li><code>w5.gaming.RatBitMulti</code> : Gaming: Rat bit multiplier.</li>
      <li><code>w5.gaming.RatCrownOdds</code> : Gaming: Rat crown odds.</li>
      <li><code>w5.gaming.RatCurrencyGain</code> : Gaming: Rat currency gain.</li>
      <li><code>w5.gaming.RatShopCost</code> : Gaming: Rat shop cost.</li>
      <li><code>w5.gaming.RatShopBonuses</code> : Gaming: Rat shop bonuses.</li>
      </ul>
      </details>

- **`w5 divinity`**: Div points, offerings, and blessing bonuses.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w5.divinity.unlinks</code> : Divinity: Allows unlinking gods at any time.</li>
      <li><code>w5.divinity.StyleLvReq</code> : Divinity: Meditation style level requirements. (lower is better).</li>
      <li><code>w5.divinity.DivPerHr</code> : Divinity: Base divinity points gained per hour.</li>
      <li><code>w5.divinity.DivPerHr_EXP</code> : Divinity: Base divinity XP gained per hour.</li>
      <li><code>w5.divinity.BlesssBonus</code> : Divinity: God blessing bonuses.</li>
      <li><code>w5.divinity.Bonus_MAJOR</code> : Divinity: Major god bonuses.</li>
      <li><code>w5.divinity.Bonus_Minor</code> : Divinity: Minor god bonuses.</li>
      <li><code>w5.divinity.OfferingCost</code> : Divinity: Offering costs. (lower is better).</li>
      <li><code>w5.divinity.OfferingOdds</code> : Divinity: Success probability for offerings.</li>
      </ul>
      </details>

- **`w5 collider`**: Free atom upgrades and better bonuses.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w5.collider.AtomsUnlocked</code> : Collider: Number of unlocked atoms (max 10).</li>
      <li><code>w5.collider.AtomCost</code> : Collider: Atom collider upgrade costs. (lower is better).</li>
      <li><code>w5.collider.AtomBonuses</code> : Collider: Bonuses provided by atoms.</li>
      <li><code>w5.collider.AtomBubbleUpgCost</code> : Collider: Atom bubble upgrade costs. (lower is better).</li>
      </ul>
      </details>

- **`w5 holes`**: Sneaking, Bravery, and Justice cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w5.holes.VillagerExpPerHour</code> : Sneaking: Villager XP gain speed.</li>
      <li><code>w5.holes.BuildCost</code> : Sneaking: Building upgrade costs. (lower is better).</li>
      <li><code>w5.holes.BucketFillRate</code> : Sneaking: Bucket fill speed.</li>
      <li><code>w5.holes.AmpMulti</code> : Sneaking: Amplifier effects.</li>
      <li><code>w5.holes.MeasurementCost</code> : Sneaking: Measurement upgrade costs. (lower is better).</li>
      <li><code>w5.holes.MeasurementBaseBonus</code> : Sneaking: Measurement base bonuses.</li>
      <li><code>w5.holes.MotherlodeEffBase</code> : Sneaking: Base efficiency for the motherlode. (lower is better).</li>
      <li><code>w5.holes.MonumentRewardMulti</code> : Sneaking: Monument rewards.</li>
      <li><code>w5.holes.MonumentROGbonuses</code> : Sneaking: Right-side monument rewards.</li>
      <li><code>w5.holes.Bravery_MinDMG</code> : Bravery: Minimum bravery damage.</li>
      <li><code>w5.holes.Bravery_MaxDMG</code> : Bravery: Maximum bravery damage.</li>
      <li><code>w5.holes.Bravery_SwordsOwned</code> : Bravery: Number of swords owned.</li>
      <li><code>w5.holes.MaxRerolls</code> : Bravery: Max rerolls allowed.</li>
      <li><code>w5.holes.MaxRevisions</code> : Bravery: Max revisions allowed.</li>
      <li><code>w5.holes.Bravery_MonsterHP</code> : Bravery: Monster HP. (lower is better).</li>
      <li><code>w5.holes.Bravery_BlueChestChanceDEC</code> : Bravery: Probability of blue chest spawn. (lower is better).</li>
      <li><code>w5.holes.BellCosts</code> : Sneaking: Bell improvement costs. (lower is better).</li>
      <li><code>w5.holes.BellBonuss</code> : Sneaking: Bell bonuses.</li>
      <li><code>w5.holes.BellExpPerHR</code> : Sneaking: Bell XP gain speed.</li>
      <li><code>w5.holes.BellEXPreq</code> : Sneaking: Bell XP requirements. (lower is better).</li>
      <li><code>w5.holes.HarpNewNote_Cost</code> : Sneaking: New harp note costs. (lower is better).</li>
      <li><code>w5.holes.HarpNoteProduced</code> : Sneaking: Harp note production.</li>
      <li><code>w5.holes.HarpPOWperHR</code> : Sneaking: Harp power gain speed.</li>
      <li><code>w5.holes.LampWishCost</code> : Sneaking: Lamp wish costs. (lower is better).</li>
      <li><code>w5.holes.LampWishPerDay</code> : Sneaking: Daily lamp wish limit.</li>
      <li><code>w5.holes.MushKillsLeft</code> : Sneaking: Remaining mushroom kills required for boss. (lower is better).</li>
      <li><code>w5.holes.J_StartCoins</code> : Justice: Starting coins.</li>
      <li><code>w5.holes.J_Happiness</code> : Justice: Starting happiness.</li>
      <li><code>w5.holes.J_Dismissals</code> : Justice: Starting dismissals.</li>
      <li><code>w5.holes.J_StartHealth</code> : Justice: Starting health.</li>
      <li><code>w5.holes.Justice_BlueChestChanceDEC</code> : Justice: Probability of blue chest spawn. (lower is better).</li>
      <li><code>w5.holes.BolaiaStudyRate</code> : Sneaking: Bolaia study speed.</li>
      <li><code>w5.holes.JarProductionPerHR</code> : Sneaking: Jar production speed.</li>
      <li><code>w5.holes.TempleTorchCost</code> : Sneaking: Temple torch costs. (lower is better).</li>
      <li><code>w5.holes.JarCollectibleBonus</code> : Sneaking: Jar collectible bonuses.</li>
      <li><code>w5.holes.JarEnchantChance</code> : Sneaking: Jar enchantment success chance.</li>
      <li><code>w5.holes.JarNewCollectibleChance</code> : Sneaking: New jar collectible discovery chance.</li>
      <li><code>w5.holes.Cost_FountainUPG</code> : Fountain: Upgrade costs. (lower is better).</li>
      <li><code>w5.holes.Fount_RoyalChance</code> : Fountain: Royal fill chance.</li>
      <li><code>w5.holes.Fount_RoyalMulti</code> : Fountain: Royal fill multiplier.</li>
      <li><code>w5.holes.Fount_MarblePerFill</code> : Fountain: Marble per fill.</li>
      <li><code>w5.holes.Fount_MarbleizeCost</code> : Fountain: Marbleize cost. (lower is better).</li>
      </ul>
      </details>

- **`w5 jargems <name> <amt>`**: Spawns jar gems.
- **`w5 lantern`**: Removes the daily limit on Blinding Lantern uses.
- **`w5 lanternreset`**: Sets today's Blinding Lantern uses (12 per day) back to 0.
- **`w5 skillcaverns`**: Removes the daily limit on skilling cavern nodes.

### World 6

- **`w6`**: Root command for World 6 cheats.
- **`w6 farming`**: Plot counts, growth timers, and overgrowth.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w6.farming.GrowthReq</code> : Farming: Plant growth time. (lower is better).</li>
      <li><code>w6.farming.OGunlocked</code> : Farming: Overgrowth shop unlock state (0 = locked, 1 = unlocked).</li>
      <li><code>w6.farming.NextOGchance</code> : Farming: Next overgrowth discovery chance.</li>
      <li><code>w6.farming.OGmulti</code> : Farming: Overgrowth bonuses.</li>
      <li><code>w6.farming.PlotOwned</code> : Farming: Number of plots owned (max 36).</li>
      <li><code>w6.farming.MarketCostType</code> : Farming: Plant type ID for market upgrades.</li>
      <li><code>w6.farming.MarketCostQTY</code> : Farming: Plant quantity for upgrades. (lower is better).</li>
      <li><code>w6.farming.NextCropChance</code> : Farming: Next plant evolution discovery chance.</li>
      <li><code>w6.farming.CropsBonusValue</code> : Farming: Crop value/bonus.</li>
      <li><code>w6.farming.CropsOnVine</code> : Farming: Crops per plant.</li>
      <li><code>w6.farming.GrowthRate</code> : Farming: Base growth rate multiplier.</li>
      <li><code>w6.farming.ExoticPurchasesAllowed</code> : Farming: Allowed exotic purchases (max 8).</li>
      <li><code>w6.farming.ExoticLVQTY</code> : Farming: Exotic level quantities.</li>
      <li><code>w6.farming.StickerDMGmulti</code> : Farming: Sticker damage multiplier.</li>
      <li><code>w6.farming.StickersPerRow</code> : Farming: Stickers per row.</li>
      <li><code>w6.farming.StickerOdds</code> : Farming: Sticker odds.</li>
      <li><code>w6.farming.AttemptMegacropGrowth</code> : Farming: Attempt megacrop growth.</li>
      <li><code>w6.farming.StickerBonus</code> : Farming: Sticker bonus.</li>
      </ul>
      </details>

- **`w6 ninja`**: Stealth, action speed, and jade cost cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w6.ninja.EmporiumCost</code> : Ninja: Emporium upgrade costs. (lower is better).</li>
      <li><code>w6.ninja.KOtime</code> : Ninja: Knockout duration. (lower is better).</li>
      <li><code>w6.ninja.ActionSpd</code> : Ninja: Action speed.</li>
      <li><code>w6.ninja.Stealth</code> : Ninja: Stealth rating.</li>
      <li><code>w6.ninja.DetectionDEC</code> : Ninja: Detection rate. (lower is better).</li>
      <li><code>w6.ninja.DoorMaxHP</code> : Ninja: Door max HP.</li>
      <li><code>w6.ninja.JadeUpgCost</code> : Ninja: Jade upgrade costs. (lower is better).</li>
      <li><code>w6.ninja.ItemStat</code> : Ninja: Item stats.</li>
      <li><code>w6.ninja.ItemFindOdds</code> : Ninja: Item find chance.</li>
      <li><code>w6.ninja.PristineBon</code> : Ninja: Pristine Charm bonuses.</li>
      </ul>
      </details>

- **`w6 summoning`**: Unit stats, mana, and essence generation.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w6.summoning.ManaStart</code> : Summoning: Starting mana in battles.</li>
      <li><code>w6.summoning.ManaRegen</code> : Summoning: Mana regeneration speed.</li>
      <li><code>w6.summoning.UnitSpd</code> : Summoning: Ally unit movement speed.</li>
      <li><code>w6.summoning.UnitHP</code> : Summoning: Ally unit HP.</li>
      <li><code>w6.summoning.UnitDMG</code> : Summoning: Ally unit damage.</li>
      <li><code>w6.summoning.UnitDODGE</code> : Summoning: Ally unit dodge probability (max 1).</li>
      <li><code>w6.summoning.EndlessUnlocked</code> : Summoning: Unlocks endless mode (1 = yes).</li>
      <li><code>w6.summoning.SummUpgBonus</code> : Summoning: Summoning upgrade bonuses.</li>
      <li><code>w6.summoning.SummRockEssGen</code> : Summoning: Essence generation rate.</li>
      <li><code>w6.summoning.UpgCost</code> : Summoning: Upgrade costs (0 = free). (lower is better).</li>
      <li><code>w6.summoning.UnitCost</code> : Summoning: Unit summoning costs. (lower is better).</li>
      <li><code>w6.summoning.RerollCost</code> : Summoning: Reroll costs (0 = free). (lower is better).</li>
      <li><code>w6.summoning.SummEXPgain</code> : Summoning: Summoning XP gain.</li>
      <li><code>w6.summoning.EnemyHP</code> : Summoning: Enemy unit HP. (lower is better).</li>
      <li><code>w6.summoning.EnemyDMG</code> : Summoning: Enemy unit damage. (lower is better).</li>
      <li><code>w6.summoning.EnemySpd</code> : Summoning: Enemy unit movement speed.</li>
      </ul>
      </details>

- **`w6 ninjaItem`**: Generates a ninja item from the selected floor/twin input.
- **`w6 sumunit`**: Sets summoning units to a chosen unit type.
- **`w6 grimoire`**: Grimoire costs and stat boosts.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w6.grimoire.GrimoireBoneQTYbase</code> : Grimoire: Bone quantity base value.</li>
      <li><code>w6.grimoire.GrimoireUpgCost</code> : Grimoire: Upgrade costs. (lower is better).</li>
      <li><code>w6.grimoire.Grimoire_HP</code> : Grimoire: HP.</li>
      <li><code>w6.grimoire.Grimoire_DMG</code> : Grimoire: Damage.</li>
      <li><code>w6.grimoire.Grimoire_ACC</code> : Grimoire: Accuracy.</li>
      <li><code>w6.grimoire.Grimoire_DEF</code> : Grimoire: Defense.</li>
      <li><code>w6.grimoire.Grimoire_CRITPCT</code> : Grimoire: Crit Chance.</li>
      <li><code>w6.grimoire.Grimoire_CRITDMG</code> : Grimoire: Crit Damage.</li>
      </ul>
      </details>

- **`w6 windwalker`**: Compass stats and drop rates.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w6.windwalker.CompassUpgCost</code> : Windwalker: Compass upgrade costs. (lower is better).</li>
      <li><code>w6.windwalker.Compass_HP</code> : Windwalker: HP.</li>
      <li><code>w6.windwalker.Compass_DMG</code> : Windwalker: Damage.</li>
      <li><code>w6.windwalker.Compass_ACC</code> : Windwalker: Accuracy.</li>
      <li><code>w6.windwalker.Compass_DEF</code> : Windwalker: Defense.</li>
      <li><code>w6.windwalker.Compass_CRITPCT</code> : Windwalker: Crit Chance.</li>
      <li><code>w6.windwalker.Compass_CRITDMG</code> : Windwalker: Crit Damage.</li>
      <li><code>w6.windwalker.Compass_MoveSpeed</code> : Windwalker: Movement speed bonus.</li>
      <li><code>w6.windwalker.TempestMultishotPCT</code> : Windwalker: Tempest multishot chance.</li>
      <li><code>w6.windwalker.CompassDustQTYbase</code> : Windwalker: Dust quantity base value.</li>
      <li><code>w6.windwalker.TempestWepDropChance</code> : Windwalker: Probability of Tempest weapon drops.</li>
      <li><code>w6.windwalker.TempestRingDropChance</code> : Windwalker: Probability of Tempest ring drops.</li>
      <li><code>w6.windwalker.TempestStoneDropChance</code> : Windwalker: Probability of Tempest stone drops.</li>
      <li><code>w6.windwalker.TempestMedallionDropChance</code> : Windwalker: Probability of Tempest medallion drops.</li>
      <li><code>w6.windwalker.PortalCostQTY</code> : Windwalker: Items required for portal access. (lower is better).</li>
      </ul>
      </details>

- **`w6 arcane`**: Arcane cultist stats and drops.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w6.arcane.ArcaneUpgCost</code> : Arcane: Arcane upgrade costs. (lower is better).</li>
      <li><code>w6.arcane.Arcane_HP</code> : Arcane: HP.</li>
      <li><code>w6.arcane.Arcane_DMG</code> : Arcane: Damage.</li>
      <li><code>w6.arcane.Arcane_ACC</code> : Arcane: Accuracy.</li>
      <li><code>w6.arcane.Arcane_DEF</code> : Arcane: Defense.</li>
      <li><code>w6.arcane.Arcane_CRITPCT</code> : Arcane: Crit Chance.</li>
      <li><code>w6.arcane.Arcane_CRITDMG</code> : Arcane: Crit Damage.</li>
      <li><code>w6.arcane.Arcane_AttackSpdPCT</code> : Arcane: Attack Speed.</li>
      <li><code>w6.arcane.ArcaneMultishotPCT</code> : Arcane: Arcane multishot chance.</li>
      <li><code>w6.arcane.TenteyeclePCT</code> : Arcane: Tenteyecle proc chance.</li>
      <li><code>w6.arcane.PrismaBubDropChance</code> : Arcane: Probability of Prisma Bubble drops.</li>
      <li><code>w6.arcane.WepDropChance</code> : Arcane: Probability of weapon drops.</li>
      <li><code>w6.arcane.RingDropChance</code> : Arcane: Probability of ring drops.</li>
      <li><code>w6.arcane.DoubleItemDropz</code> : Arcane: Probability of double item drops.</li>
      <li><code>w6.arcane.ExtraTachyon</code> : Arcane: Extra tachyon gain.</li>
      <li><code>w6.arcane.ExtraTachyonMulti</code> : Arcane: Extra tachyon bonuses.</li>
      <li><code>w6.arcane.ArcaneTachyonQTYbase</code> : Arcane: Tachyon quantity base value.</li>
      <li><code>w6.arcane.ArcaneMobSpawnQTY</code> : Arcane: Mobs spawned by Arcane Crystal ability.</li>
      <li><code>w6.arcane.CrystalChargeReq</code> : Arcane: Kill requirement to spawn Arcane mobs. (lower is better).</li>
      <li><code>w6.arcane.TimeLeft</code> : Arcane: Remaining time for the Arcane Barrier encounter.</li>
      </ul>
      </details>

- **`w6 emperor`**: Unlimited attempts for the Emperor.
- **`w6 endless`**: Makes summoning endless mode an easy win.
- **`w6 sneaksymbol`**: 100% Sneak Symbol chance.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w6.sneaksymbol.SneakSymbolChanceBase</code> : Sneaking: Base chance for Sneak Symbol procs.</li>
      </ul>
      </details>
- **`w6 royal`**: Royal Guardian cheats. By default: double statue upgrade odds and statue bonus, free statue upgrades, half-price armory upgrades, double rat damage and parchment drops. Each value can be changed under `w6.royal` in the config.

### World 7

- **`w7`**: Root command for World 7 cheats.
- **`w7 spelunk`**: Stamina, amber, and drop rate cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.spelunk.POW</code> : Spelunking: Spelunking power.</li>
      <li><code>w7.spelunk.StaminaMax</code> : Spelunking: Maximum stamina.</li>
      <li><code>w7.spelunk.StaminaRegenRate</code> : Spelunking: Stamina regeneration speed.</li>
      <li><code>w7.spelunk.OverstimFillRate</code> : Spelunking: Overstim fill speed.</li>
      <li><code>w7.spelunk.AmberGain</code> : Spelunking: Amber gain.</li>
      <li><code>w7.spelunk.AmberDropChance</code> : Spelunking: Probability of primary amber drops.</li>
      <li><code>w7.spelunk.AmberDropChance2nd</code> : Spelunking: Probability of secondary amber drops.</li>
      <li><code>w7.spelunk.EscapeRopeChance</code> : Spelunking: Escape rope find chance.</li>
      <li><code>w7.spelunk.TollExitTax</code> : Spelunking: Toll exit tax. (lower is better).</li>
      <li><code>w7.spelunk.SpelunkingEfficiency</code> : Spelunking: Spelunking efficiency.</li>
      <li><code>w7.spelunk.SpelunkingSpeed</code> : Spelunking: Spelunking speed. (lower is better).</li>
      <li><code>w7.spelunk.ExaltDropChance</code> : Spelunking: Probability of exalt drops.</li>
      <li><code>w7.spelunk.PrismaDropChance</code> : Spelunking: Probability of prisma drops.</li>
      <li><code>w7.spelunk.MiscDropChance</code> : Spelunking: Probability of miscellaneous item drops.</li>
      <li><code>w7.spelunk.GoldPieceDropChance</code> : Spelunking: Probability of gold piece drops.</li>
      <li><code>w7.spelunk.w7itemDropChance</code> : Spelunking: Probability of World 7 item drops.</li>
      <li><code>w7.spelunk.blingbagDropChance</code> : Spelunking: Probability of bling bag drops.</li>
      <li><code>w7.spelunk.ShadowStrikeChance</code> : Spelunking: Probability of Shadow Strike procs.</li>
      <li><code>w7.spelunk.GrandDiscoveries_FindChance</code> : Spelunking: Grand Discovery find chance.</li>
      <li><code>w7.spelunk.RockPOWreq</code> : Spelunking: Rock power requirements. (lower is better).</li>
      <li><code>w7.spelunk.RockHP</code> : Spelunking: Rock HP. (lower is better).</li>
      </ul>
      </details>

- **`w7 gallery`**: Bonus multipliers and podium unlocks.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.gallery.GalleryBonusMulti</code> : Gallery: All gallery-provided bonuses.</li>
      <li><code>w7.gallery.InitializeTrophyBonuses</code> : Gallery: Logic for initializing trophy bonuses.</li>
      <li><code>w7.gallery.InitializeNametagBonuses</code> : Gallery: Logic for initializing nametag bonuses.</li>
      <li><code>w7.gallery.PodiumsOwned_Lv4</code> : Gallery: Level 4 podiums owned (max 19).</li>
      </ul>
      </details>

- **`w7 sushi`**: Cheats for the sushi minigame (level requirements, costs, fuel, xp).
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.sushi.UpgLvREQ</code> : Sushi: Upgrade level requirements. (lower is better).</li>
      <li><code>w7.sushi.UpgCost</code> : Sushi: Upgrade costs. (lower is better).</li>
      <li><code>w7.sushi.FuelCost</code> : Sushi: Fuel costs. (lower is better).</li>
      <li><code>w7.sushi.FuelGen</code> : Sushi: Fuel generation.</li>
      <li><code>w7.sushi.FuelCap</code> : Sushi: Fuel capacity.</li>
      <li><code>w7.sushi.CurrencyperHR</code> : Sushi: Currency per hour.</li>
      <li><code>w7.sushi.KnowledgeXP_req</code> : Sushi: Knowledge XP requirements. (lower is better).</li>
      <li><code>w7.sushi.KnowledgeXP_multi</code> : Sushi: Knowledge XP multiplier.</li>
      </ul>
      </details>

- **`w7 reef`**: Free Coral Reef.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.reef.ReefCost</code> : Reef: Costs. (lower is better).</li>
      </ul>
      </details>

- **`w7 clam`**: Clam promotion and bonus cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.clam.ClamPromochance</code> : Clams: Probability of clam promotion.</li>
      <li><code>w7.clam.ClamBonuses</code> : Clams: Clam-provided bonuses.</li>
      <li><code>w7.clam.ClamPearlValue</code> : Clams: Pearl value.</li>
      <li><code>w7.clam.Clam_BlackPearlValue</code> : Clams: Black pearl value.</li>
      <li><code>w7.clam.Clam_Cost</code> : Clams: Clam costs. (lower is better).</li>
      <li><code>w7.clam.Clam_PearlUpgReq</code> : Clams: Pearl upgrade requirements. (lower is better).</li>
      <li><code>w7.clam.Clam_Mobs</code> : Clams: Mob spawns.</li>
      </ul>
      </details>

- **`w7 coralkid`**: Free Coral Kid upgrades.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.coralkid.CoralKidUpgCost</code> : Coral Kid: Upgrade costs. (lower is better).</li>
      </ul>
      </details>

- **`w7 bigfish`**: Free Big Fish upgrades.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.bigfish.BigFishCost</code> : Big Fish: Costs. (lower is better).</li>
      </ul>
      </details>

- **`w7 bubba`**: Happiness, meat slicing, and petting cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.bubba.MeatsliceRate</code> : Bubba: Meat slicing speed.</li>
      <li><code>w7.bubba.UpgCost</code> : Bubba: Upgrade costs. (lower is better).</li>
      <li><code>w7.bubba.DoubleLVchancePCT</code> : Bubba: Double level chance on upgrade.</li>
      <li><code>w7.bubba.DailyPetting</code> : Bubba: Daily petting limit.</li>
      <li><code>w7.bubba.DailyPet_HappinessQTY</code> : Bubba: Happiness gained from petting.</li>
      <li><code>w7.bubba.DailyPet_HappinessFromUpg</code> : Bubba: Happiness gained from upgrades.</li>
      <li><code>w7.bubba.HappinessLoss</code> : Bubba: Happiness decay rate. (lower is better).</li>
      <li><code>w7.bubba.CharismaTraitSPD</code> : Bubba: Charisma trait speed.</li>
      <li><code>w7.bubba.CharismaTraitREQ</code> : Bubba: Charisma trait requirements. (lower is better).</li>
      <li><code>w7.bubba.CharismaBonus</code> : Bubba: Charisma bonuses.</li>
      <li><code>w7.bubba.GiftPassiveBonus</code> : Bubba: Gift-provided passive bonuses.</li>
      <li><code>w7.bubba.Dice_Result</code> : Bubba: Modifier for dice roll results.</li>
      <li><code>w7.bubba.SmokeMeat_Multi</code> : Bubba: Smoked Meat gain.</li>
      <li><code>w7.bubba.SpareCoins_Multi</code> : Bubba: Spare Coins gain.</li>
      </ul>
      </details>

- **`w7 zenith`**: Zenith market costs and bonuses.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.zenith.ZenithMarketCost</code> : Zenith: Market upgrade costs. (lower is better).</li>
      <li><code>w7.zenith.ZenithMarketBonus</code> : Zenith: Market-provided bonuses.</li>
      </ul>
      </details>

- **`w7 spelunkmana`**: No stamina cost for spelunking.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.spelunkmana.StaminaCostMulti</code> : Spelunking: No stamina cost in spelunking.</li>
      <li><code>w7.spelunkdepth</code> : Spelunking: Current depth (one-shot, resets to 0 after use).</li>
      </ul>
      </details>

- **`w7 spelunkdepth`**: Sets current spelunk depth once (resets after use).
- **`w7 minehead`**: Minehead cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.minehead.UpgCost</code> : Minehead: Upgrade costs. (lower is better).</li>
      <li><code>w7.minehead.DailyTries</code> : Minehead: Daily tries.</li>
      <li><code>w7.minehead.MaxHP_You</code> : Minehead: Max HP.</li>
      <li><code>w7.minehead.BaseDMG</code> : Minehead: Base damage.</li>
      <li><code>w7.minehead.CurrentOutgoingDMG</code> : Minehead: Outgoing damage.</li>
      <li><code>w7.minehead.CurrencyGain</code> : Minehead: Currency gain.</li>
      <li><code>w7.minehead.BluecrownOdds</code> : Minehead: Blue crown odds.</li>
      <li><code>w7.minehead.JackpotOdds</code> : Minehead: Jackpot odds.</li>
      <li><code>w7.minehead.JackpotTiles</code> : Minehead: Jackpot tiles.</li>
      <li><code>w7.minehead.InstaRevealsTotal</code> : Minehead: Total insta reveals.</li>
      </ul>
      </details>
- **`w7 research`**: Research cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.research.AFKgainsRatePCT</code> : Research: AFK gains rate.</li>
      <li><code>w7.research.MaxRoll</code> : Research: Max roll.</li>
      <li><code>w7.research.RollsPerDay</code> : Research: Rolls per day.</li>
      <li><code>w7.research.MagnifiersOwned</code> : Research: Magnifiers owned.</li>
      <li><code>w7.research.ResearchEXPrateObj</code> : Research: EXP rate object.</li>
      <li><code>w7.research.ObservationInsightExpRate</code> : Research: Insight EXP rate.</li>
      <li><code>w7.research.Kalei_MultiBase</code> : Research: Kaleidoscope base multi.</li>
      <li><code>w7.research.TinyCogsPerDay</code> : Research: Tiny cogs per day.</li>
      <li><code>w7.research.MSA_BonusRewards</code> : Research: MSA bonus rewards.</li>
      <li><code>w7.research.SmallCogBonus</code> : Research: Small cog bonuses.</li>
      <li><code>w7.research.SmallCogBonusTOTAL</code> : Research: Total small cog bonuses.</li>
      </ul>
      </details>
- **`w7 glimbo`**: Glimbo cheats.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>w7.glimbo.Glimbo_Cost</code> : Glimbo: Glimbo cost. (lower is better).</li>
      <li><code>w7.glimbo.GlimboDRmulti</code> : Glimbo: Drop rate multiplier.</li>
      </ul>
      </details>
- **`w7 jelly`**: Jelly Operator cheats. By default: half upgrade costs and cell EXP needed, no upgrade level requirement, and double daily tries, blood cells, cell damage, cell speed and EXP. Change them under `w7.jelly` in the config.
- **`w7 menagerie`**: Luminous Menagerie cheats. By default: double Lumi gain and Scurge EXP, half Pink and Silver Jelly costs and Scurge EXP needed. Change them under `w7.menagerie` in the config.

---

## Account-wide cheats

- **`wide`**: Root command for account-wide cheats.
- **`wide gembuylimit`**: Raises purchase limits for stackable gem shop items.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>gembuylimit</code> : Sets max purchase count for stackable Gem Shop items.</li>
      </ul>
      </details>

- **`wide mtx`**: Everything in the Gem Shop costs 0 gems.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.mtx</code> : Gem Shop costs set to 0.</li>
      </ul>
      </details>

- **`wide post`**: Post Office upgrades are free.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.post</code> : Post Office costs set to 0.</li>
      </ul>
      </details>

- **`wide guild`**: Guild upgrades cost nothing.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.guild</code> : Guild costs set to 0.</li>
      </ul>
      </details>

- **`wide task`**: Merit Shop tasks cost 0.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.task</code> : Task costs set to 0.</li>
      </ul>
      </details>

- **`wide quest`**: Removes item requirements from quests.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.quest</code> : Quest item requirements removed.</li>
      </ul>
      </details>

- **`wide star`**: Star Signs cost 0 star points.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.star</code> : Star point requirements set to 0.</li>
      </ul>
      </details>

- **`wide giant`**: 100% chance for a giant mob to spawn.
- **`wide plunderous`**: 100% chance for plunderous mobs.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.plunderous.allcharacters</code> : Enables plunderous mob bonuses for all characters.</li>
      </ul>
      </details>

- **`wide candy`**: Use Time Candy anywhere (including towns).
- **`wide candytime <min>`**: Changes 1-hour Candy duration.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.candytime</code> : Buffs 1 hr candys in minutes.</li>
      </ul>
      </details>

- **`wide bigmodel`**: Sets all player model sizes on spawn.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.bigmodel</code> : Sets player model scale factor.</li>
      </ul>
      </details>

- **`wide cardpassive`**: All cards always give passive bonuses.

- **`wide eventitems`**: Unlimited event item drops.
- **`wide autoloot`**: Automatically loots everything on the map.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.autoloot.itemstochest</code> : Automatically sends looted items to the chest.</li>
      <li><code>wide.autoloot.moneytochest</code> : Automatically sends looted money to the chest.</li>
      <li><code>wide.autoloot.zenithfarm</code> : Zenith farming drops are excluded from autoloot and drop normally.</li>
      <li><code>wide.autoloot.materialfarm</code> : Monster material drops are excluded from autoloot and drop normally.</li>
      <li><code>wide.autoloot.hidenotifications</code> : Hides loot and money notifications.</li>
      </ul>
      </details>

- **`wide perfectobols`**: Automatically rolls perfect stats for your class when swapping characters.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.perfectobols.preferredstat</code> : The stats that should be rolled when using perfectobols (e.g., PRIMARY, STR).</li>
      </ul>
      </details>

- **`wide autoparty`**: Auto-invites players on screen to your party.
- **`wide arcade`**: Free arcade shop upgrades.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.arcade.ArcadeCost</code> : Arcade Shop costs. (lower is better).</li>
      </ul>
      </details>

- **`wide eventspins`**: Unlimited event wheel spins.
- **`wide dartshop`**: Free upgrades in the dart shop.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.dartshop.DartsUpgCost</code> : Dart Shop upgrade costs. (lower is better).</li>
      </ul>
      </details>

- **`wide hoopshop`**: Free upgrades in the hoop shop.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>wide.hoopshop.HoopsUpgCost</code> : Hoop Shop upgrade costs. (lower is better).</li>
      </ul>
      </details>

- **`wide gems`**: Freezes your gem count so it doesn't go down.
- **`wide nodmg`**: Performance boost: hides all damage numbers.
- **`wide hidenames`**: Hides all character names.
- **`wide noanim`**: Disables game animations.
- **`wide guildpoints`**: Adds 1200 points to your guild.
- **`wide cardcopy`**: Syncs your current card set across all characters.
- **`wide storagecap`**: Removes the cap on storage stacks. The Atom Collider stops converting while it's on.
- **`wide autoboss`**: Reloads a boss map automatically after you defeat its boss.
- **`wide votebonus`**: Turns on every Ballot and Meritocracy bonus.

---

## Minigame cheats

- **`minigame`**: Root command for minigame cheats.
- **`minigame mining`**: Mining minigame cheat.
- **`minigame fishing`**: Fishing minigame cheat.
- **`minigame catching`**: Catching minigame cheat.
- **`minigame choppin`**: Choppin minigame cheat.
- **`minigame poing`**: Poing minigame cheat.
- **`minigame hoops`**: Hoops minigame cheat.
- **`minigame darts`**: Darts minigame cheat.
- **`minigame wisdom`**: Wisdom Monument minigame cheat.
- **`minigame scratch`**: Event Scratch minigame cheat.
- **`minigame minehead`**: Minehead minigame visual reveal cheat.
- **`minigame log`**: Gaming log minigame card reveal cheat.
- **`minigame valentine`**: Valentine chocolate minigame cheat.
- **`minigame goldrush`**: Gold pot rush ball drop speed cheat.
- **`minigame instawheel`**: Spins the event wheel instantly, without changing the odds.

---

## Combat and multipliers

### Godlike powers

Very strong combat cheats. **High ban risk.**

- **`godlike`**: Root command for godlike cheats.
- **`godlike reach`**: Attack reach set to 666.
- **`godlike crit`**: 100% crit chance and boosted damage.
- **`godlike ability`**: No cooldowns or mana costs.
- **`godlike food`**: Food is never consumed.
- **`godlike hitchance`**: 100% accuracy.
- **`godlike intervention`**: Divine Intervention CD resets instantly.
- **`godlike speed`**: Weapon attack speed multiplier.
- **`godlike card`**: Boss cards get a large stat multiplier.
- **`godlike poison`**: Bubo poison ticks instantly.
- **`godlike respawn`**: Mobs respawn as soon as they die.
      <details>
      <summary>Config</summary>
      <ul>
      <li><code>godlike.respawn</code> : Mob respawn time (lower is faster).</li>
      </ul>
      </details>

- **`godlike hp`**: You cannot lose health.

### Stat multipliers

Multiplies specific stats. **Don't go overboard or you'll get shadowbanned.**

- **`multiply`**: Root command for multiplier cheats.
- **`multiply damage`**: Damage multiplier.
- **`multiply efficiency`**: Skilling efficiency multiplier.
- **`multiply afk`**: AFK gain multiplier.
- **`multiply drop`**: Drop rarity multiplier.
- **`multiply money`**: Coin drop multiplier.
- **`multiply classexp`**: Class XP multiplier.
- **`multiply skillexp`**: Skill XP multiplier.
- **`multiply crystal`**: Crystal spawn rate.
- **`multiply shopstock`**: Stock quantity in shops.
- **`multiply printer`**: Printer sample output.
- **`multiply carrycap`**: Inventory capacity multiplier.


---

## Dangerous commands

These can break your save or get you banned quickly. **Back up your save first.**

- **`lvl <type> <lvl>`**: Directly sets levels for skills, alchemy, or buildings.
- **`class <class_name>`**: Forcibly changes your character class.
- **`wipe <subcommand>`**: Deletes parts of your save.
  - `wipe inv`: Wipes your inventory.
  - `wipe invslot`: Wipes one inventory slot.
  - `wipe chest`: Wipes chest inventory.
  - `wipe chestslot`: Wipes one chest slot.
  - `wipe forge`: Wipes forge queue and quantities.
  - `wipe overpurchases`: Resets overbought gem items to safe limits.
  - `wipe cogs`: Wipes non-player construction cogs.
  - `wipe ribbon`: Wipes ribbon storage.
  - `wipe invlocked`: Wipes only non-locked inventory slots.
  - `wipe chips`: Wipes lab chips storage.
  - `wipe jargems`: Wipes jar gems storage.
  - `wipe legends`: Wipes legend talents.
  - `wipe prisma`: Wipes prisma bubbles.
  - `wipe exalted`: Wipes exalted stamps.
  - `wipe sumdoubler`: Wipes summoning doublers.
  - `wipe exp [skill_name|all]`: Resets corrupted skill XP to 0.
- **`chng <code>`**: Executes raw Javascript in the game engine.
- **`equipall`**: Lets you equip any item regardless of requirements.
- **`fix_save <attr>`**: Dumps a game attribute to memory.
- **`fix_write <attr>`**: Writes a saved attribute back to the game.
- **`fix_magnifier`**: Fixes magnifier data.

---

## Internal tools

Debug commands for inspecting game data.

- **`gga <path>`**: Get Game Attribute values.
- **`ggk <path>`**: Get Game Attribute keys.
- **`egga <path>`**: Evaluate and Get Game Attribute values.
- **`eggk <path>`**: Evaluate and Get Game Attribute keys.