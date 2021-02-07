# BlueMap
If BlueMap is installed, CivsExtras will hook into it automatically and display markers for Civs' regions.
Markers are grouped by town or type, depending on the region being inside a town or not. You can toggle marker's visibility using BlueMap's sidebar.

## Config
```yaml
bluemap:
  show-underground-regions: false # If true, creates markers for regions that are underground.
```

## Icons
To change the marker icon for a certain region type, modify the `dynmap-marker` field for that region inside Civs files and reload CivsExtras.
```yaml
type: region
icon: CHEST
shop-icon: COAL_ORE
dynmap-marker: hammer
```

Valid icon names are shown below:
![](https://i.imgur.com/CGIxFZe.png)

## Attribution
The icons used by CivsExtras are emojis designed by [OpenMoji](https://openmoji.org/) – the open-source emoji and icon project. License: CC BY-SA 4.0