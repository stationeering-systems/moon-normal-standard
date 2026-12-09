# FARM DISTRIBUTION - SYSTEM OPERATIONS MANUAL

## SYSTEM PURPOSE
Directs delivery of seeds and plant yield either for replanting or for downstream processing.

## FUNCTIONAL OVERVIEW
* Monitors crop state to determine where to direct harvested yield

## HARDWARE INTERFACE
* **d0:** Plant Hash (any device with a Setting)
* **d1:** Seed Hash (any device with a Setting)
* **d2:** Crop Manager
* **d3:** Vending Machine
* **d4:** Stacker
* **d5:** Digital Chute Flipflop Splitter

## CROP LIFECYCLE STAGES
| Stage         | State   | Route             | Vends        |
|---------------|---------|-------------------|--------------|
| CollectSeeds  | STANDBY | PROCESS           | Decayed Food |
| CollectSeeds  | ACTIVE  | PLANT             | Seeds        |
| HarvestPlants | STANDBY | PLANT             | Seeds        |
| HarvestPlants | ACTIVE  | PLANT             | Seeds        |
| PlantCrop     | STANDBY | PLANT             | Plants       |
| PlantCrop     | ACTIVE  | PLANT/PROCESS[^1] | Plants       |

[^1]: Route changes to PROCESS when the max number of stacks are delivered or there is no more supply to plant