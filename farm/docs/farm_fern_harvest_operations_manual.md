# FARM FERN HARVEST OPERATIONS MANUAL

## SYSTEM PURPOSE
Signals when the fern crop should be yielded

## FUNCTIONAL OVERVIEW
Triggers when:
* Combined oxygen and carbon dioxide supply is not enough to meet target demand
* Current oxygen supply is more than double targeted demand
* Efficiency of the crop drops below 50%

## HARDWARE INTERFACE
* **d0:** Target Oxygen Rate (any device with `Setting`)

## CONFIGURATION PARAMETERS
| Variable            | Description                               | Setting               |
|---------------------|-------------------------------------------|-----------------------|
| `Confidence`        | Degree of certainty                       | `1.65`                |
| `Variance`          | Plant variability per generation          | `0.02`                |
| `Threshold`         | Efficiency threshold to trigger a harvest | `0.5`                 |
| `OxygenPipe`        | (label)                                   | `"OxygenPipe"`        |
| `CarbonDioxidePipe` | (label)                                   | `"CarbonDioxidePipe"` |

