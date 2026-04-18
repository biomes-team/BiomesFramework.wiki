# Music Control

You can add music, restrict the music to only play in a specific biome, and restrict it to only play during certain weather or events.

To do this, add the `BiomesCore.DefModExtensions.Song_MapRestrictions` extension to your song. Here is an example song def that only plays on tropical type biomes, only while raining during an eclipse.

```xml
  <SongDef>
    <clipPath>TropicThunder</clipPath>
    <allowedTimeOfDay>Day</allowedTimeOfDay>
    <modExtensions>
        <li Class="BiomesCore.DefModExtensions.Song_MapRestrictions">
            <biomeDefNameRestrictions>
                <li>TropicalSwamp</li>
                <li>TropicalRainforest</li>
                <li>BiomesIslands_TropicalIsland</li>
                <li>BiomesIslands_TropicalArchipelago</li>
            </biomeDefNameRestrictions>
            <weatherDefNameRestrictions>
                <li>Rain</li>
                <li>FoggyRain</li>
            </weatherDefNameRestrictions>
            <biomeDefNameRestrictions>
                <li>Eclipse</li>
            </biomeDefNameRestrictions>
        </li>
    </modExtensions>
  </SongDef>
```