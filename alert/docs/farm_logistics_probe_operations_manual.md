# (3) FARM LOGISTICS PROBE - SYSTEM OPERATIONS MANUAL

## SYSTEM PURPOSE
Monitors crop logistics to ensure that there is enough supply to meet demand

## FUNCTIONAL OVERVIEW
* Monitors splitter count
* Monitors crop size

## CONFIGURATION PARAMETERS
| Variable        | Description                           | Setting    |
|-----------------|---------------------------------------|------------|
| `Supply`        | label                                 | `"Supply"` |
| `Demand`        | label                                 | `"Demand"` |

## SENSORS
| Device            | Label  | Purpose                      |
|-------------------|--------|------------------------------|
| Logic Reader      | Supply | Monitors supply availability |
| Logic Reader      | Demand | Monitors current crop demand |

## ALERT STATES
| Condition | Alert            |
|-----------|------------------|
| No supply | 23 (WARN)        |
| No demand | 13 (MAINTENANCE) |
