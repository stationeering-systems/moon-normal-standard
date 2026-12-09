# FARM MANAGER - SYSTEM OPERATIONS MANUAL

## SYSTEM PURPOSE
Maintains and tracks the cultivation cycle of the crop.

## FUNCTIONAL OVERVIEW
* Tracks the cultivation cycle of the crop:
  * 0-1: Collect Seeds
  * 2-3: Harvest Plants 
  * 4+: Plant Crop 
* Directs the LArRE along the stations across the linear rail loop 
* Performs various actions at each station depending on the cultivation state and the station the LArRE is positioned

## HARDWARE INTERFACE
* **d0:** LArRE
* **d1:** Target Population (any device with `Setting`)
* **d2:** Harvest Signal (any device with `Setting`)
* **d3:** Digital Chute FlipFlop Splitter

## CROP LIFECYCLE STAGES
| Stage         | State   | Behavior                                                |
|---------------|---------|---------------------------------------------------------|
| CollectSeeds  | STANDBY | Wait for distro reset                                   |
| CollectSeeds  | ACTIVE  | Collect seeds from each plant                           |
| HarvestPlants | STANDBY | Wait for harvest signal (or target population increase) |
| HarvestPlants | ACTIVE  | Clear all plant trays; collect yield                    |
| PlantCrop     | STANDBY | Wait for seeds/plants in export bins                    |
| PlantCrop     | ACTIVE  | Plant seeds up to population target                     |