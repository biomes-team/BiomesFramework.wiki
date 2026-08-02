# Terrain Control

This system precisely controls which terrain a plant may grow on. It allows plants to be restricted to any type of terrain, in any combination.
It works through a string list added to both the terrain def and the plant def with a modextension.

Let's start with terrain:
```xml
<Operation Class="PatchOperationAddModExtension">
  <xpath>/Defs/TerrainDef[defName = "WaterShallow"]</xpath>
  <value>
  <li Class="BiomesCore.DefModExtensions.Biomes_PlantControl">
    <terrainTags>
      <li>Water</li>
      <li>Shallow</li>
      <li>Fresh</li>
    </terrainTags>
  </li>
  </value>
</Operation>
```
In the above patch, we add the `Biomes_PlantControl` modextension to the terrain `WaterShallow`.
Inside the modextension, we add the `terrainTags` list, which then in turn is given the tags `Water`,`Shallow`, and `Fresh`.
Worth noting here is that `terrainTags` will accept literally any string.

After that, we need to add the modextension to our plant. To understand how that works, let's look at the xml def for the lilypad in the chromatic oasis biome:
```xml
    <modExtensions>
        <li Class="BiomesCore.DefModExtensions.Biomes_PlantControl">
			<terrainTags>
				<li>Water</li>
				<li>Fresh</li>
				<li>Shallow</li>
				<li>ChestDeep</li>
				<li>Deep</li>
			</terrainTags>
        </li>
    </modExtensions>
```
Since the lilypad is a new plant, we add the modextension directly to the plant def. However, you can of course also patch it like we did with the terrain.
The modextension is once again `Biomes_PlantControl`, which once again contains `terrainTags`. The important thing here is that the lilypad must have all the tags that the shallow water does. As we can see, the tags on the lilypad are `Water`, `Fresh`, `Shallow`, `ChestDeep`, and `Deep`.
All the needed tags are present, as well as a few others. Once again, remember that you can give the terrain literally any string as a tag, and so long as the plant has a matching tag, it will be able to grow on that terrain.

You can use this system to define terrains outside the "standard" tags we use in Biomes!, which are currently:
```xml
Water
Soil
Deep
ChestDeep
Shallow
Fresh
Salty
Sandy
Boggy
Muddy
Rocky
Loose
Solid
Icy
```

# Other Plant Control
`<growingHours>0.25~0.8</growingHours>` This tag controls when your plant grows and when its rest period is. If you leave out this tag, it will default to vanilla growing hours. Use this for nocturnal plants!

`<optimalTemperature>6~42</optimalTemperature>` Controls the optimal temperature range for the growth of this plant. If the temperature is too far outside of the range, the plant will not grow at all.

If the base temperature of the biome is too far from the vanilla values, it might also be necessary to set `<alwaysGrowthSeason>true</alwaysGrowthSeason>` in the BiomesMap.

`<needsRest>true</needsRest>` Controls whether your plant has a resting period at all.

# DefModExtensions

### BiomesCore.DefModExtensions.Biomes_PlantControl

Plants with this `DefModExtension` can have different graphics in different biomes. They can also force using the immature graphic when the plant is not fully grown. Usually, the immature graphic is only used for harvestable plants before they can be harvested.

Using this `DefModExtension` also requires adding `<thingClass>BMT.BiomesPlant</thingClass>` to the plant.

```xml
<thingClass>BMT.BiomesPlant</thingClass>
<modExtensions>
	<li Class="BiomesCore.DefModExtensions.CustomGraphicsPlantDef">
		<forceUseImmature>true</forceUseImmature>
		<graphicsPerBiome>
			<li Class="BiomesCore.DefModExtensions.BiomeGraphics">
				<biomes>
					<li>BMT_CrystalCaverns</li>
					<li>BMT_FungalForest</li>
					<li>BMT_EarthenDepths</li>
				</biomes>
				<graphicPath>BMT_Caverns/Things/Plant/Animu/Animushroom</graphicPath>
			</li>
		</graphicsPerBiome>
	</li>
</modExtensions>
```


### BiomesCore.DefModExtensions.PlantHarvestMemoryExtension

Plants with this `DefModExtension` give the harvesting pawn a ThoughDef memory upon harvesting.

```xml
<modExtensions>
	<li Class="BiomesCore.DefModExtensions.PlantHarvestExtension">
		<memory>AteWithoutTable</memory>
		<extraHarvests>
			<li>
				<harvestedThingDef>Wood</harvestedThingDef>
				<harvestYield>5</harvestYield>
				<harvestChance>0.7</harvestChance>
				<harvestMinGrowth>0.5</harvestMinGrowth>
				<minSkillLevel>0</minSkillLevel>
			</li>
		</extraHarvests>
	</li>
</modExtensions>
```

### BiomesCore.DefModExtensions.AdditionalHarvestDrops

Plants with this `DefModExtension` drop additional items upon harvesting, defined below witha corresponding def and yield, working the same as the vanilla dropped item.

```xml
        <modExtensions>
            <li Class="BiomesCore.DefModExtensions.AdditionalHarvestDrops">
                <defs>
                    <li>Steel</li>
                </defs>
                <yields>
                    <li>20</li>
                </yields>
            </li>
        </modExtensions>
```

# ThingComps

All comps require `<tickerType>Normal</tickerType>`

### CompPlantPolluteOverTime

Plants with this comp and not dying, begin to pollute the area at a set percentage of growth at set times per day.
¡¡Absolutely needs Biotech as a prerequisite!!

```xml
<li MayRequire="Ludeon.RimWorld.Biotech" Class="BiomesCore.CompProperties_PlantPolluteOverTime">
	<cellsToPollutePerDay>6</cellsToPollutePerDay>
	<growthProgress>1</growthProgress>
</li>
```

### CompPlantReleaseGas

Plants with this comp begin to release rimworld hardcoded gas (BlindSmoke, [MayRequireBiotech] ToxGas, RotStink and maybe Unused) at a set percentage of growth and in a set area, dependent of its growth, with an effect.

```xml
<li Class="BiomesCore.CompProperties_PlantReleaseGas">
	<gasType>RotStink</gasType>
	<cellsToFill>3</cellsToFill>
	<effecterReleasing>GasReleasing</effecterReleasing>
	<growthProgress>0.6</growthProgress>
</li>
```

### CompPlantReleaseGasOnDeath

Plants with this comp release rimworld hardcoded gas (BlindSmoke, [MayRequireBiotech] ToxGas, RotStink and maybe Unused) upon death in a set area, after reaching the defined growthProgress of the plant, with an effect.

```xml
<li Class="BiomesCore.CompProperties_PlantReleaseGasOnDeath">
	<gasType>RotStink</gasType>
	<cellsToFill>3</cellsToFill>
	<effecterReleasing>GasReleasing</effecterReleasing>
	<growthProgress>0.6</growthProgress>
</li>
```

### CompPlantReleaseGasOnDamage

Plants with this comp release rimworld hardcoded gas (BlindSmoke, [MayRequireBiotech] ToxGas, RotStink and maybe Unused) upon damage in a set area, after reaching the defined growthProgress of the plant, with an effect. Very similar to CompPlantReleaseGasOnDeath, but triggers every time damage is taken.

```xml
<li Class="BiomesCore.CompProperties_PlantReleaseGasOnDamage">
	<gasType>RotStink</gasType>
	<cellsToFill>3</cellsToFill>
	<effecterReleasing>GasReleasing</effecterReleasing>
	<growthProgress>0.6</growthProgress>
</li>
```

### CompPlantReleaseSpore

Plants with this comp begin to spawn a mote (overlayed graphic- thing) at a set percentage of growth and in a set area, dependent of its growth. This plant adds a hediff in this area to bodyparts of pawns with the fleshtype flesh (animals, with humans, without insectoids or mechanoids). The hediff percentage will be calculated as shown below.

``` baseSeverity * plant growth * (1 - pawn toxic environment resistance) ```

```xml
<li Class="BiomesCore.CompProperties_PlantReleaseSpore">
	<moteDef>Mote_SkulltopSpores</moteDef>
	<hediffDef>BMT_HediffSkulltopSpores</hediffDef>
	<partsToAffect>
		<li>Lung</li>
	</partsToAffect>
	<countToAffect>2</countToAffect>
	<cellsToFill>2</cellsToFill>
	<baseSeverity>0.2</baseSeverity>
	<growthProgress>0.1</growthProgress>
</li>
```

### CompPlantProximityExplosive

Plants with this comp combine the compProximityFuse with the compExplosive and with a growth query, but without the wick effect.
Like in compExplosive, there are many pre and post explosion settings and they behave the same as in Rimworld (Vanilla / Core).

```xml
<li Class="BiomesCore.CompProperties_PlantProximityExplosive">
	<explosiveRadius>4.9</explosiveRadius>
	<explosiveDamageType>Extinguish</explosiveDamageType>
	<postExplosionSpawnThingDef>Filth_Water</postExplosionSpawnThingDef>
	<postExplosionSpawnChance>1</postExplosionSpawnChance>
	<postExplosionSpawnThingCount>1</postExplosionSpawnThingCount>
	<applyDamageToExplosionCellsNeighbors>true</applyDamageToExplosionCellsNeighbors>
	<explosionEffect>ExtinguisherExplosion</explosionEffect>
	<explosionSound>BMT_WaterSplash</explosionSound>
	<Proxitarget>Fire</Proxitarget>
	<Proxiradius>4.9</Proxiradius>
	<growthProgress>0.6</growthProgress>
	<growthAfterExplosion>0.4</growthAfterExplosion>
</li>
```

Elements needed are:
```
<proxiTarget> or <proxiGroup> What thingDef or ThingRequestGroup will trigger the explosion.
<proxiRadius> In what radius will it trigger.
<growthProgress> At what growth percentage will it activate.
<explosiveDamageType> What DamageDefOf damage type is used in the explosion.
<explosiveRadius> What radius will the explosion be, reduced by lower growth of the plant.
```
Optional elements are:
```
<minBodySize> What Pawns (ThingRequestGroup) minimum body size will trigger the explosion.
<growthAfterExplosion> set the growth of thee plant after explosion.
<detonateOnDamageTaken> same as startWickOnDamageTaken, but without the wick.
<applyDamageToExplosionCellsNeighbors>

<damageAmountBase> <armorPenetrationBase> <damageFalloff> <propagationSpeed> <chanceToStartFire>

<preExplosionSpawnThingDef> <preExplosionSpawnChance> <preExplosionSpawnThingCount>
<postExplosionSpawnThingDef> <postExplosionSpawnChance> <postExplosionSpawnThingCount>
<postExplosionGasType>

<requiredDamageTypeToExplode> <explodeOnKilled>

<explosionEffect> <explosionSound> <doVisualEffects>
```
