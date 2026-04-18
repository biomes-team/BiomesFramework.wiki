### ButcheredPrey

`BiomesCore.StockGenerators.ButcheredPrey` simulates animals being hunted in the current tile's biome, and adds the results of butchering them to the stock of the trader. Each animal type is assigned a random chance, and then a few types are chosen. This makes animals that are less wild, and animals that are more frequent in the biome, to be more frequently chosen as prey.

```xml
<stockGenerators>
	<li Class="BiomesCore.StockGenerators.ButcheredPrey">
		<!-- Total number of animal types to be generated. -->
		<kindCountRange>2~3</kindCountRange>
		<!-- Number of prey to generate for each chosen animal type. totalPriceRange can be used instead if desired. -->
		<countRange>1</countRange>
		<!-- Choose only animals with a wildness value between this interval. -->
		<wildnessRange>0.3~0.8</wildnessRange>
		<!-- Only consider animals that could survive the current temperatures. -->
		<checkTemperature>true</checkTemperature>
		<!-- Resource amounts obtained from generated prey will be multiplied by this value. -->
		<butcheringEfficiency >0.75</butcheringEfficiency >
	</li>
</stockGenerators>
```

### Herder

`BiomesCore.StockGenerators.Herder` chooses some animal types matching the criteria given to the stock generator. Then it generates the specified number for each animal type, guaranteeing at least one mating pair. The generator with also add their leather and animal products. If any of the chosen animals lays fertilized eggs, some of them will also be in stock.

***Note:*** Currently, the *CompProperties_AnimalProduct* comp from Vanilla Expanded Framework is not supported by this StockGenerator.

```xml
<stockGenerators>
	<li Class="BiomesCore.StockGenerators.Herder">
		<!-- Total number of animal types to be generated. -->
		<kindCountRange>2</kindCountRange>
		<!-- Total price range of the animals generated for each chosen animal type. countRange can be used instead if desired. -->
		<totalPriceRange>800~1400</totalPriceRange>
		<!-- Will only choose animals with one of these tags. -->
		<tradeTags>
			<li>AnimalFarm</li>
		</tradeTags>
		<!-- Choose only animals with a wildness value between this interval. -->
		<wildnessRange>0~0.7</wildnessRange>
		<!-- Only consider animals that could survive the current temperatures. -->
		<checkTemperature>true</checkTemperature>
		<!-- Generates this market value of leather for each chosen animal. -->
		<leatherPriceRange>110~230</leatherPriceRange>
		<!-- Generates this amount of each animal product produced by each chosen animal. Wool is considered an animal product for this value. -->
		<animalProductPriceRange>150~280</animalProductPriceRange>
		<!-- Generates this amount of fertilized eggs for any chosen animal that lays eggs. -->
		<fertilizedEggCountRange>1~2</fertilizedEggCountRange>
	</li>
</stockGenerators>
```

### HighQualityItems

`BiomesCore.StockGenerators.HighQualityItems` generates items with a higher quality than normal. Any `maxTechLevelGenerate` value set in the XML may be ignored if the trader comes from a faction, as it will use the faction's technology level instead. Final quality follows a gaussian curve centered on the minimum. Small values are way more common than larger ones.

```xml
<stockGenerators>
	<li Class="BiomesCore.StockGenerators.HighQualityItems">
		<!-- List of items with quality to generate. -->
		<thingDefs>
			<li>Bow_Recurve</li>
			<li>Gun_BoltActionRifle</li>
		</thingDefs>
		<!-- Number of items to generate for each chosen item type. totalPriceRange can be used instead if desired. -->
		<countRange>1~2</countRange>
		<!-- Minimum quality to generate, and also the most common value. -->
		<minQuality>Good</minQuality>
		<!-- Maximum quality to generate, and also the most infrequent value. -->
		<maxQuality>Legendary</maxQuality>
	</li>
</stockGenerators>
```