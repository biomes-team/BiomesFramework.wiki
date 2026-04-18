# Islands

Add this to your BiomeDef to make it generate as an island:

```xml
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
        <isIsland>true</isIsland>
	<islandShapes>
		<li>Smooth</li>
		<li>Rough</li>
		<li>Crescent</li>
		<li>Pair</li>
	</islandShapes>
        <allowBeach>false</allowBeach>
	<hasScatterables>true</hasScatterables>	
</li>
</modExtensions>
```

`BiomesCore.DefModExtensions.BiomesMap` is the modExtension that gives you access to the map generating tools.

`<isIsland>true</isIsland>` generates your map as an island. It does this using the fertility grid, with higher "fertility" values towards the center. See the terrainsByFertility section in any Biomes! Islands biome for an example of how this works.

`<islandShapes>` is a list of shapes you want to use. By default, all island shapes are included and randomized. Your options are:
* Large single island: [Smooth](https://imgur.com/eA4hSmX), [Rough](https://imgur.com/iCTf1xv), and [Crescent](https://imgur.com/XJJmyCX)
* Multiple islands: [Pair](https://imgur.com/L3HEXlx), [Cluster](https://imgur.com/2I6OC1h), and [Broken](https://imgur.com/Yo9UsWL)

`<allowBeach>false</allowBeach>` stops the vanilla map generation from [pasting a beach](https://imgur.com/vwnCqLJ) onto coastal maps or island maps

`<hasScatterables>true</hasScatterables>` Vanilla map generation will disable ruins, ancient dangers, and steam geysers on maps that are out in the ocean below sea level. Set true to re-enable these if needed. 

# Oasis

## 1.5 and earlier

```xml
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
        <isOasis>true</isOasis>
</li>
</modExtensions>
```

Same modExtension as before, this time with the Oasis tag. This will generate a large shape in the center for a lake, and will push hills slightly towards the edges of the map.

[Example maps](https://imgur.com/E428jZR)

## 1.6 and later

Removed isOasis flag. Instead, add these gensteps to your biome:
```xml
<extraGenSteps>
  <li>BMT_GenstepOasisElevation</li>		<!-- pushes mountains slightly out of the oasis and towards the edges of the map -->
  <li>BMT_GenstepOasisTerrain</li>		<!-- generates the actual oasis -->
</extraGenSteps>
``` 

The new Oasis generation is much more configurable in xml. All tags are optional, but you must use at least one terrain tag for anything to show up. Tags for size, shape, and so on will default to reasonable values. Example of new Oasis configuration:

```xml
<modExtensions>
    	<li Class="BiomesCore.DefModExtensions.BiomesMap">
		<oasisOuterTerrain>Soil</oasisOuterTerrain>		<!-- outermost terrain -->
		<oasisShoreTerrain>SoilRich</oasisShoreTerrain>	
		<oasisShallowTerrain>WaterShallow</oasisShallowTerrain>
		<oasisDeepTerrain>WaterDeep</oasisDeepTerrain>		<!-- innermost terrain -->
		
		<!-- tags below show default values -->
		<oasisCtrVarPct>.15</oasisCtrVarPct>			<!-- max distance from center of map, as a % of map size -->		
		<oasisSizeMapPct>.45~.55</oasisSizeMapPct>		<!-- oasis size, as % of map size. Does not include shore terrain(s) -->

		<oasisShallowPct>0.5</oasisShallowPct>			<!-- % of oasis to be shallow water. 0-1 -->
		<oasisShorePct>0.2</oasisShorePct>			<!-- width of shore terrain, as a % of oasis size -->
		<oasisOuterPct>0.2</oasisOuterPct>			<!-- width of outer terrain, as a % of oasis size -->
		<oasisNoiseRange0_10>4~5</oasisNoiseRange0_10>		<!-- 0 is a perfect circle, 10 is a cluster of lakes -->
	</li>
</modExtensions>
```


# Caverns

```xml
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
	<isCavern>true</isCavern>
	<cavernShapes>
		<li>Vanilla</li>
		<li>TunnelNetwork</li>
		<li>Smooth</li>
		<li>Tubes</li>
		<li>LargeChambers</li>
		<li>SmallChambers</li>
	</cavernShapes>
</li>
</modExtensions>
```

Cavern maps will be fully roofed. Toxic Fallout and Eclipse are blocked from occurring on Cavern maps.

The "vanilla" cavern shape option will generate a vanilla map with vanilla mountains, but roofed. Here are what the other shape options look like: https://imgur.com/a/zHGelkW

# Misc

This mod extension can be added to ore, to limit what biomes it can spawn in
```xml
<modExtensions>
<li Class="BiomesCore.DefModExtensions.BiomesMap">
	<allowedBiomes>
		<li>TemperateForest</li>
		<li>TemperateSwamp</li>
	</allowedBiomes>
</li>
</modExtensions>

Special terrain in Biomes! Core:
Lava, Def name is "Terrain_NaturalTerrain", properties are heat and light production, damage to anything within 1 tile, and setting fire to flammable things within 1 tile.
```