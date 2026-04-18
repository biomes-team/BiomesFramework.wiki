### CompRuinedWithoutWater

`BiomesCore.ThingComponents.CompProperties_RuinedWithoutWater` is a comp that can replace the vanilla `CompProperties_TemperatureRuinable`. It functions the same way, except that items with this comp will also gradually ruin if left outside of water.

This can be used for eggs of aquatic creatures, requiring them to be stored in water.

```xml
<comps>
  <li Class="BiomesCore.ThingComponents.CompProperties_RuinedWithoutWater">
	<minSafeTemperature>-1</minSafeTemperature>
	<maxSafeTemperature>32</maxSafeTemperature>
	<progressPerDegreePerTick>0.00001</progressPerDegreePerTick>
  </li>
</comps>
```

### CompDamageImmunities & CompHediffImmunities
Comps adding damage/hediff immunities to pawns, with an option to toggle text motes:

```xml
<comps>
  <li Class="BiomesCore.CompProperties_DamageImmunities">
    <throwText>true</throwText>
    <textColor>(255,200,200)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <damageDefs>
      <li>AcidScratch</li>
      <li>AcidBurn</li>
    </damageDefs>
  </li>
  <li Class="BiomesCore.CompProperties_HediffImmunities">
    <throwText>true</throwText>
    <textColor>(0,255,0)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <hediffDefs>
      <li>HedExt_Acid</li>
      <li>HedExt_AcidBurn</li>
    </hediffDefs>
  </li>
</comps>
```
Preview:

![vgy.me](https://i.vgy.me/OAdhxN.gif)

### CompAnimalsAroundThing

The thing will periodically spawn a pawn around it. Spawned pawns will follow their spawner thing, but are not hostile to colonists. This pawn can also be applied to animals.

```xml
<li Class="BiomesCore.ThingComponents.CompProperties_CompAnimalsAroundThing">
        <!-- Pawn to spawn. -->
	<pawnDef>BMT_Jellypot</pawnDef> 
        <!--
        When this thing spawns, it will automatically spawn 1 pawn.
        Then it will periodically spawn more until reaching 3.
        -->
	<pawnCount>1~3</pawnCount>
        <!-- Will try to spawn another pawn after this time interval. --> 
	<pawnSpawnIntervalDays>1.2~1.5</pawnSpawnIntervalDays>
        <!-- Sound to play when a new pawn is created. -->
	<spawnSound>Hive_Spawn</spawnSound>
</li>
```

### CompTerrainRecolour

When this thing spawns or is loaded, it will take its color from the terrain under it. Since this comp is intended for static things such as buildings, it will never change its color if it gets moved. Using this comp requires adding the `CompColorable` comp too.

```xml
<comps>
	<li>
		<compClass>CompColorable</compClass>
	</li>
	<li Class="BiomesCore.ThingComponents.CompProperties_CompTerrainRecolor" />
</comps>
```

### DropChunksWhenDestroyed

When this thing is destroyed or deconstructed, it will generate a random number of chunks around it. The type of these chunks depends on the terrain type in which the thing was standing before being destroyed.

```xml
<modExtensions>
	<li Class="BiomesCore.DefModExtensions.DropChunksWhenDestroyed">
		<chunkCountRange>1~2</chunkCountRange>
	</li>
</modExtensions>
```

### StuffQualityOffset

Apply an offset to the quality of any item creafted and any building constructed from this material.
Optionally, set a minimum and maximum quality for anything created from this material.

```xml
<modExtensions>
	<li Class="BiomesCore.DefModExtensions.StuffQualityOffset">
		<qualityOffset>-1</qualityOffset>
		<minQuality>Awful</qualityOffset>
		<maxQuality>Excellent</qualityOffset>
	</li>
</modExtensions>
```

### HediffCompCorpseSpawner

Spawns creatures upon pawn death. Example XML below to show usage

```xml
  <HediffDef>
    <defName>TEST_beaveritis</defName>
    <label>beaveritis</label>
    <description>spawns beaver on death</description>
	<hediffClass>HediffWithComps</hediffClass>
    <defaultLabelColor>(0.9, 1.0, 0.35)</defaultLabelColor>
    <comps>
      <li Class="BiomesCore.HediffCompProperties_CorpseSpawner">
        <pawn>Alphabeaver</pawn> <!-- must be set to a pawnkinddef -->
		<pawnCountRange>3~8</pawnCountRange> <!-- default 1 -->
		<bloodCountRange>16~30</bloodCountRange> <!-- default 3~6 -->
		<bloodRadius>3</bloodRadius> <!-- default 2 -->
		<forceParentFaction>false</forceParentFaction> <!-- default false -->
		<bloodDef>Filth_Blood</bloodDef> <!-- default Filth_Blood -->
      </li>
    </comps>
  </HediffDef>
```

### CompProperties_HiveSpawner


```xml
<ThingDef ParentName="BuildingNaturalBase">
	<defName>Hive</defName>
	<label>hive</label>
	<description>A hive of giant insects.</description>
	<thingClass>Building</thingClass>
	<graphicData>
		<texPath>ThingDefs/NewHive</texPath>
		<graphicClass>Graphic_Random</graphicClass>
		<drawSize>4,4</drawSize>
	</graphicData>
	<altitudeLayer>Building</altitudeLayer>
	<rotatable>false</rotatable>
	<fillPercent>0.5</fillPercent>
	<statBases>
		<MaxHitPoints>230</MaxHitPoints>
		<Flammability>0.5</Flammability>
	</statBases>
	<pathCost>42</pathCost>
	<receivesSignals>true</receivesSignals>
	<blockWind>true</blockWind>
	<tickerType>Normal</tickerType>
	<passability>PassThroughOnly</passability>
	<comps>
		<li Class="BiomesCore.CompProperties_HiveSpawner">
			<spawnablePawnKinds>
				<!-- Any number of PawnKindDefs. A random one is selected upon spawn. -->
				<li>PAWN_KIND_DEFNAME</li>
			</spawnablePawnKinds>
			<spawnSound>Hive_Spawn</spawnSound>
                        <!-- If not empty, spawns the specified pawn after being killed. -->
			<pawnKindSpawnAfterKill></pawnKindSpawnAfterKill>
			<!-- If greater than 0, then when the hive first spawns, the hive will immediately spawn the specified number of insects. -->
			<initialPawnCount>0</initialPawnCount>
			<maxPawnCount>3</maxPawnCount>
			<pawnSpawnIntervalDays>5~9</pawnSpawnIntervalDays>
                        <!-- Radius for attacking a enemy. Most likely it is calculated from the pawn, not from the hive. -->
			<defendRadius>7</defendRadius>
                        <!-- Patrol radius. Should be calculated from the hive. -->
			<wanderRadius>6</wanderRadius>
			<!-- The faction to which the insect will belong. The faction is mandatory, since without it the AI ​​most likely will not work. -->
			<faction>Insect</faction>
			<!-- In theory, a custom faction is not needed. And the hive can easily work with the vanilla faction. -->
		</li>
	</comps>
</ThingDef>
```