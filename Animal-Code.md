### CompPackHunter

`BiomesCore.CompProperties_PackHunter` makes predators hunt in groups. Specifically, when one of them starts hunting, all other pawns of the same type within configurable range will join the hunt. Predators hunting as a pack will go for larger/stronger prey, based on the `packConfidenceBonusPerMember`.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_PackHunter">
        <joinHuntRange>24</joinHuntRange>
        <joinMaxPain>0.3</joinMaxPain>
        <packConfidenceBonusPerMember>0.25</packConfidenceBonusPerMember>
    </li>
</comps>
```

### CompPackDefense

`BiomesCore.CompProperties_PackDefense` makes creatures retaliate as a group. When any of them is attacked, all other pawns of the same type within configurable range will attack the original attacker. Predators are less likely to attack animal groups with this comp, based on the given `predatorConfidencePenalty`.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_PackDefense">
        <baseChance>0.9</baseChance>
        <attackerMaxDistance>30</attackerMaxDistance>
        <joinDefenseRange>20</joinDefenseRange>
        <joinMaxPain>0.3</joinMaxPain>
        <maxNumMeleeAttacks>3</maxNumMeleeAttacks>
        <expiryInterval>500</expiryInterval>
        <attackDoorIfTargetLost>true</attackDoorIfTargetLost>
        <canBashFences>false</canBashFences>
        <predatorConfidencePenalty>100</predatorConfidencePenalty>
    </li>
</comps>
```

### CompEvolveAtFixedAge

`BiomesCore.CompProperties_EvolveAtFixedAge` can be used to make a creature turn into another creature or thing at a given biological age.
Either set `evolveIntoPawnKindDef` if it should evolve into a living creature (pawn), or `evolveIntoThingDef` if it should evolve into an inanimate object. In the former case, faction and gender will be carried over to the new pawn, but nothing else.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_EvolveAtFixedAge">

        <!-- only use one of these two: -->
        <evolveIntoPawnKindDef>SomePawnKindDef</evolveIntoPawnKindDef>
        <evolveIntoThingDef>SomeThingDef</evolveIntoThingDef>

        <ageInDays>600</ageInDays>
        <carryOverAge>false</carryOverAge>

        <filthAmount>10</filthAmount>
        <filthDef>Filth_AmnioticFluid</filthDef>
        <evolveSound>Hive_Spawn</evolveSound>

        <inspectionStringKey>SomeTranslationKey</inspectionStringKey>
  </li>
</comps>
```

### AnimalControl

Animal control allows for making a creature feed on blood from living creatures, off of terrain or off of custom things on the map. When a creature feeds on the blood of another, it does not cause them to aggro. The latter is best used for creatures too small to feasily harm a plant or that would eat things too small to see in game, such as bugs.

```xml
<modExtensions>
    <li Class="BiomesCore.DefModExtensions.Biomes_AnimalControl" MayRequire="BiomesTeam.BiomesCore">
        <isBloodDrinkingAnimal>true</isBloodDrinkingAnimal>
        <isCustomThingEater>false</isCustomThingEater> <!-- use in combination with comp CustomThingEater -->
        <isBottomFeeder>false</isBottomFeeder> <!-- use in combination with comp BottomFeeder -->
    </li>
</modExtensions>
```
1.5 Only:

Added to ThingDef of predators.
```xml
<modExtensions>
    <li Class="BiomesCore.DefModExtensions.Biomes_AnimalControl" MayRequire="BiomesTeam.BiomesCore">
	<!-- Allows you to limit predators in the choice of animals they can hunt. Any ThingDefs. -->
        <canHuntOnlyOnDefs>
	   <li>Cat</li>
	</canHuntOnlyOnDefs>
    </li>
</modExtensions>
```

### CompCustomThingEater

Allows for a creature to eat filth or other custom things and reduce hunger upon doing so. Great for anything that likes to eat detritus or gross stuff!

In addition to the comp, this also requires the flag in AnimalControl to be set.

```xml
<modExtensions>
    <li Class="BiomesCore.DefModExtensions.Biomes_AnimalControl" MayRequire="BiomesTeam.BiomesCore">
        <isCustomThingEater>true</isCustomThingEater>
    </li>
</modExtensions>
<comps>
    <li Class="BiomesCore.CompProperties_CustomThingEater">
        <filthNutrition>0.3</filthNutrition> <!-- Will eat any kind of filth and gain 0.3 nutrition from it. -->
        <thingsToNutritionMapper>
            <li>Filth_RubbleRock~2</li> <!-- will eat rock rubble and gain 2 nutrition from it. -->
            <li>Filth_Slime~2</li> <!-- will eat slime and gain 2 nutrition from it. This overrides the filthNutrition value. -->
        </thingsToNutritionMapper>
    </li>
</comps>
```

### CompBottomFeeder

Allows for a creature to eat off of terrain on the map. Any terrain with the specified tag can be eaten.
In addition to the comp, this also requires the flag in AnimalControl to be set.

```xml
<modExtensions>
    <li Class="BiomesCore.DefModExtensions.Biomes_AnimalControl" MayRequire="BiomesTeam.BiomesCore">
        <isBottomFeeder>true</isBottomFeeder>
    </li>
</modExtensions>
<comps>
    <li Class="BiomesCore.CompProperties_BottomFeeder">
        <feedingTerrainTag>Water</feedingTerrainTag>
        <effecterDef>EatFish</effecterDef>
        <shouldGlow>false</shouldGlow> <!-- for this to work, you need to give them the comp "CompProperties_DefaultOffGlower" -->
        <eatWhileMoving>true</eatWhileMoving> <!-- for "filter feeding" behaviour, can not be combined with glowing -->
        <foodGainPerTick>0.002</foodGainPerTick>
    </li>
</comps>
```

### CompAnimalThingSpawner

This comp is made for animals that spawn items. Items dropped by wild animals outside the home area are forbidden, items spawned in the home area or by tame animals are not.

```xml
<comps>
    <li Class="BiomesCore.ThingComponents.CompProperties_AnimalThingSpawner">
        <thingToSpawn>BMT_DinoFeather</thingToSpawn>
        <spawnCount>10</spawnCount>
        <spawnIntervalRange>750000~900000</spawnIntervalRange>
        <saveKeysPrefix>DinoFeather</saveKeysPrefix>
    </li>
</comps>
```

### CompPassiveSelfHeal

Animals with this comp will heal their injuries automatically. Specify the cooldown of this ability in ticks, the amount to heal, and whether it can only heal bleeding injuries.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_PassiveSelfHeal">
        <cooldown>1000</cooldown>
        <healFactor>10</healFactor>
        <onlyHealBleeding>true</onlyHealBleeding>
    </li>
</comps>
```

### CompMakeFilthTrail

Animals with this comp will leave behind a filth trail when they move around.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_MakeFilthTrail">
        <cooldown>0</cooldown>
        <filthDef>Filth_Slime</filthDef>
    </li>
</comps>
```

### CompLurePrey

Predators with `BiomesCore.CompProperties_LurePrey` will attract prey and wait before attacking until it's close to them.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_LurePrey">
        <preyApproachTimeout>5000</preyApproachTimeout>
        <attackOnDistance>3</attackOnDistance>
    </li>
</comps>
```

### CompHarvestAnimalProduct

Creatures with `BiomesCore.CompProperties_HarvestAnimalProduct` will produce something over time, that can be harvested by animal handlers.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_HarvestAnimalProduct">
        <thingDef>BMT_XyrionTail</thingDef> <!-- Thing to be produced -->
        <harvestIntervalDays>6</harvestIntervalDays> <!-- Number of days until the resource is produced. -->
        <baseResourceAmount>40</baseResourceAmount> <!-- Base amount of the resource, will be scaled by animal body size. -->
        <!-- LanguageData string to use for reporting resource growth to the user when the animal is selected. -->
        <resourceGrowthReportString>BMT_XyrionTailGrowth</resourceGrowthReportString>
    </li>
</comps>
```
### CompSleepGraphic

The creature will use an alternate graphic when it sleeps.

```xml
<comps>
  <li Class="BiomesCore.ThingComponents.CompProperties_CompSleepGraphic">
    <!-- Only change the graphic when the creature is sleeping under a roof. -->
    <roofedOnly>true</roofedOnly>
    <!-- Graphic to use for each life stage when the creature is sleeping. -->
    <sleepGraphicData>
      <li>
        <graphicClass>Graphic_Single</graphicClass>
        <texPath>BMT_Caverns/Things/Animal/Brownbat/Bat_Hanging</texPath>
        <drawSize>0.8</drawSize>
      </li>
      <li>
        <graphicClass>Graphic_Single</graphicClass>
        <texPath>BMT_Caverns/Things/Animal/Brownbat/Bat_Hanging</texPath>
        <drawSize>1.0</drawSize>
      </li>
      <li>
        <graphicClass>Graphic_Single</graphicClass>
        <texPath>BMT_Caverns/Things/Animal/Brownbat/Bat_Hanging</texPath>
        <drawSize>1.2</drawSize>
      </li>
    </sleepGraphicData>
  </li>
</comps>
```

### CompDefensiveReaction

When an animal with this comp is attacked, it will apply a Hediff to itself for a configurable duration, and also change its graphic. This is for example used for snails (retracting into their shell) or Pillbugs rolling up for defense.

```xml
<comps>
    <li Class="BiomesCore.CompProperties_DefensiveReaction">
        <duration>500</duration> <!-- duration in ticks -->
        <minPain>0</minPain> <!-- minimum amount of pain required to trigger the reaction -->
        <graphicSuffix>Shell</graphicSuffix> <!-- suffix applied to the normal texPath of the pawn's graphics -->
        <useMultiGraphic>false</useMultiGraphic> <!-- is the defense graphic multi-directional, defaults to false -->
        <hediffs> <!-- a list of hediffs to apply -->
            <li>BMT_GiantSnailDefense</li>
        </hediffs>
    </li>
</comps>
```

### HermaphroditicAnimal

This ThinkTreeDef will make animals use simultaneous hermaphroditic reproduction. To use it, the following node must be added to the `<race>` of the animal:

```xml
<race>
	<thinkTreeMain>BMT_HermaphroditicAnimal</thinkTreeMain>
	<hasGenders>false</hasGenders>
	...
```

If the animal is also an egg layer, their `CompProperties_EggLayer` must have an additional node called `eggLayFemaleOnly`:

```xml
<li Class="CompProperties_EggLayer">
	<eggLayFemaleOnly>false</eggLayFemaleOnly>
	...
```

### CompCorpseThingSpawner

Spawn a thingDef and filthDef with a set amount and DeSpawn the Corpse at pawns death.

```xml
<li Class="BiomesCore.CompProperties_CorpseThingSpawner">
    <thingDef>BMT_GelatinousRaptorDessicated</thingDef>
    <resourceAmount>1</resourceAmount>
    <filthDef>Filth_GelatinousSlime</filthDef>
    <filthAmount>10</filthAmount>
</li>
```

### CompExplodeOnDeath

Makes a given animal explode on death. Supports parameters available in vanilla's `CompProperties_Explosive`.

```xml
<li Class="BiomesCore.ThingComponents.CompProperties_ExplodeOnDeath">
	<explosiveRadius>2.66</explosiveRadius>
	<explosiveDamageType>ToxGas</explosiveDamageType>
	<postExplosionGasType>ToxGas</postExplosionGasType>
</li>
```

### CompDieOnDamage

Gives a given animal a chance of dying when damaged.

```xml
<li Class="BiomesCore.ThingComponents.CompProperties_DieOnDamage">
	<procChance>0.55</procChance>
</li>
```

### CompSpawnGasOnTakeDamage

Makes a given animal spawn gas when damaged.

```xml
<li Class="BiomesCore.ThingComponents.CompProperties_SpawnGasOnTakeDamage">
	<gasType>RotStink</gasType>
	<chance>0.75</chance>
	<amount>255</amount>
</li>
```

### CompetitionHunterModExtension

A ModExtension for an animal which makes a predator's species eligible for hunting. Can be activated for male and female independently and is off (false) for both genders by default.

```xml
<modExtensions>
	<li Class="BiomesCore.DefModExtensions.CompetitionHunterModExtension">
		<maleEnabled>true</maleEnabled>
		<femaleEnabled>false</femaleEnabled>
	</li>
</modExtensions>
```

### PreferenceHunterModExtension

A ModExtension for an animal which allows a list of specified thingdefs to be 1000 times more likely to be hunted than other prey when choosing what to hunt.

```xml
    <modExtensions>
      <li Class="BiomesCore.DefModExtensions.PreferenceHunterModExtension">
        <huntingPrefs>
          <li>BMT_Varmot</li>
        </huntingPrefs>
      </li>
    </modExtensions>
```
### WaterWalkerModExtension

A ModExtension for an animal which makes them aquatic and unable to walk on land. They do need the water seeker and water cell cost to move properly in water though.

Add this to the animal ThingDef:

```xml
<modExtensions>
      <li Class="WaterWalker.WaterWalkerExtension"/>
</modExtensions>
```

This will make it stuck on water.

(Optional) add this to the animal ThingDef's `<race>`:

```xml
<waterSeeker>true</waterSeeker>
<waterCellCost>1</waterCellCost>
<canFishForFood>true</canFishForFood>
```

This will make it manouver quicker on water, like a water creature would, and makes it fish for food in case Odyssey is installed.