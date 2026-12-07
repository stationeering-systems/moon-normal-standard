# FUEL ORDER - SYSTEM OPERATIONS MANUAL

## SYSTEM PURPOSE
Compares EMA demand with current inventory to determine the purchase amounts of each required commodity.

## FUNCTIONAL OVERVIEW
* Computes the amount of dirty volatiles to purchase based on EMA and flow rate requirements
* Computes the amount of oxygen to purchase EMA
* Computes the amount of pollutant to purchase based on Volatile content

## HARDWARE INTERFACE
* **d0:** EMA
* **d1:** Volatiles (Logic Memory)
* **d2:** Oxygen (Logic Memory)
* **d3:** Pollutant (Logic Memory)

## CONFIGURATION PARAMETERS
| Variable               | Description                                        | Setting               |
|------------------------|----------------------------------------------------|-----------------------|
| `MethaneRatio`         | Ratio of mixture from methane storage              | `0.68`                |
| `OxygenRatio`          | Ratio of mixture from oxygen storage               | `0.32`                |
| `PollutantContentMax`  | Maximum pollutant content of the feedstock mixture | `0.103082`            |
| `Period`               | Replenishment period (ticks)                       | `7200`                |
| `InhaledCarbonDioxide` | Nominal conversion CO2 rate per plant-hour         | `17.3`                |
| `WaterUsage`           | Estimated water allotment per plant-hour           | `2.15`                |
| `VolatilesPipe`        | (label)                                            | `"VolatilesPipe"`     |
| `MethanePipe`          | (label)                                            | `"MethanePipe"`       |
| `OxygenPipe`           | (label)                                            | `"OxygenPipe"`        |
| `CarbonDioxidePipe`    | (label)                                            | `"CarbonDioxidePipe"` |
| `WaterPipe`            | (label)                                            | `"WaterPipe"`         |

## PURCHASE FORMULAS
Each formula derives the net purchase quantity for a commodity from the current demand signal and inventory state.  Results are converted into trader request units (1 unit = 100 moles), rounded up, and floored at zero.

### VOLATILES
Derives the dirty volatiles needed to meet one target supply horizon of fuel demand, accounting for fuel already produced, processed methane on hand, and the methane-equivalent content of unprocessed volatiles already in storage.

```
target_moles = EMA * 100
target_moles = (target_moles * MethaneRatio - MethanePipe_moles) / MethaneRatio
target_moles = target_moles - (VolatilesPipe_moles * (1 - VolatilesPipe_ratioPollutant))
target_moles = target_moles * (1 + 4 * VolatilesPipe_volume / Period * (1 / VolatilesPipe_volume + 0.01))
result = ceil(target_moles / 100), min 0
```

**Inventory sources:**  
* `MethanePipe_moles`: total moles of processed methane (includes pollutant blend)
* `VolatilesPipe_moles`: total moles of unprocessed volatiles in storage
* `VolatilesPipe_ratioPollutant`: current pollutant fraction in the unprocessed tank, used to recover the methane-equivalent volume
* `VolatilesPipe_volume`: total volatiles pipe volume

### OXYGEN
Derives the oxygen needed to meet fuel demand oxygen fraction.

```
target_moles = (EMA * 100 * OxygenRatio) - OxygenPipe_moles
result = ceil(target_moles / 100), min 0
```

**Inventory sources:**  
* `OxygenPipe_moles`: total moles of oxygen in storage

### POLLUTANT
Derives the pollutant needed to bring the unprocessed volatiles tank to the target blend ratio.  Unlike Volatiles and Oxygen, this formula is purely inventory-driven and does not consume the EMA directly.  
The target blend ratio is expressed as an internal mixture fraction rather than the nominal 3% external ratio.  Adding pollutant changes the total mixture volume, so the target must account for pollutant's own contribution to that volume, while still providing a usable mixture:

```
ratio_gap = PollutantContentMax - VolatimesPipe_ratioPollutant
target_moles = (ratio_gap / (1 - PollutantContentMax)) * VolatilesPipe_moles
result = floor(target_moles / 100), min 0
```

**Inventory sources:**  
* `VolatilesPipe_moles`: total moles of unprocessed volatiles in storage
* `VolatilesPipe_ratioPollutant`: current pollutant fraction of the unprocessed tank

### Water
Derives the amount of water needed to convert the current carbon dioxide supply into oxygen.  Water is sold by the liter (55.6 mol/L).

```
target_moles = VolatilesPipe_ratioCarbonDioxide * VolatilesPipe_moles + CarbonDioxidePipe_moles
target_moles = target_moles / InhaledCarbonDioxide * WaterUsage - WaterPipe_moles
target_liters = ceil(target_moles / 55.6), min 0
```

**Inventory sources:**
* `VolatilesPipe_moles`: total moles of unprocessed volatiles in storage
* `VolatilesPipe_ratioCarbonDioxide`: current carbon dioxide fraction in the unprocessed tank
* `CarbonDioxidePipe_moles`: total moles of carbon dioxide in storage
* `WaterPipe_moles`: total moles of water in storage