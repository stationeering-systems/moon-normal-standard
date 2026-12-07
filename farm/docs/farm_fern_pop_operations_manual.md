# FARM FERN POPULATION SIZER OPERATIONS MANUAL

## SYSTEM PURPOSE
Determines the target population size of a fern crop that would produce oxygen at a specified rate.

## FUNCTIONAL OVERVIEW
* Sets the water allocation for the crop
* Compares the target production rate compared to the current oxygen supply to calculate the size of the crop 
* Binds the crop size to physical infrastructure and the resource availability 
* Can be configured to operate across multiple crops by providing an index offset
  * Index=0 would represent a crop sized for 1-48 plants
  * Index=1 would represent a crop sized for 49-96 plants

## HARDWARE INTERFACE
* **d0:** Target Oxygen Rate (any device with `Setting`)
* **d1:** Crop Index (default 0 if not set)
* **d2:** Parcel Size (default 50 GU if not set)

## CONFIGURATION PARAMETERS
| Variable               | Description                                      | Setting        |
|------------------------|--------------------------------------------------|----------------|
| `MaxCrop`              | Max number of plants assigned within a crop      | `48`           |
| `WaterPrecision`       | Precision offset when calculating water flow - L | `0.001`        |
| `InhaledCarbonDioxide` | Amount of carbon dioxide inhaled - mol/hr        | `17.3`         |
| `GrowTime`             | Time to reach maturity - s                       | `2401`         |
| `OxygenPipe`           | (label)                                          | `"OxygenPipe"` |

## MAINTENANCE AND TROUBLESHOOTING

### Population size is less than target production rate

**STEP 1: Check oxygen supply**

1.1 Is the amount of stored oxygen greater than target rate?
* IF NO  - Continue to Step 2.1
* IF YES - System Normal, target rate is reduced based on the amount of available supply

**STEP 2: Check atmospheric conditions**

2.1 Is there enough carbon dioxide in the atmosphere to support the crop to maturity?
* IF NO  - System Normal, target crop size is bounded to active CO2 levels
* IF YES - Continue to Step 2.2

2.2 Are there any contaminants in the atmosphere?
* IF NO  - Continue to Step 3.1
* IF YES - System Normal, a new crop will not be planted with contaminants present

**Step 3: Check water levels**

3.1 Is the liquid volume regulator on?
* IF NO  - Turn on the regulator
* IF YES - Continue to Step 3.2

3.2 Is there enough water to support the crop to maturity?
* IF NO  - System Normal, water pipe network must contain required water amount per 100 L
* IF YES - Further investigation required