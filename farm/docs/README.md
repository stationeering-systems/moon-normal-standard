# System Documentation

This directory contains operational documentation for key infrastructure used in Farming Systems.

## Available Manuals
- **[Farm Production Systems Readiness Checklist](#readiness-checklist)**
- **[Farm Ventilation Operations Manual](./farm_vent_operations_manual.md)**
- **[Farm Manager Operations Manual](./farm_manager_operations_manual.md)**
- **[Farm Distribution Operations Manual](./farm_distro_operations_manual.md)**
- **[Farm Fern Harvest Operations Manual](./farm_fern_harvest_operations_manual.md)**
- **[Farm Fern Population Operations Manual](./farm_fern_pop_operations_manual.md)**

### Probes
- **[(7) Farm Environment Operations Manual](../../alert/docs/farm_environ_probe_operations_manual.md)**
- **[(3) Farm Logistics Operations Manual](../../alert/docs/farm_logistics_probe_operations_manual.md)**

## Readiness Checklist

This checklist must be completed before full system integration.  It ensures that all power systems are flashed, wired, labeled, and verified.

---

### Grow Light Timer

1. Turn on the GROW-LIGHT power network
2. Ensure that all logic devices are turned on (including the stop watch)
3. Verify that grow lights turn on when the stop watch time < light timer setting
4. Verify that grow lights turn off when the stop watch time >= light timer setting
5. Verify that the stop watch duration never exceeds the time limit setting

### Crop

1. Turn on the CROP power network
2. Ensure that all non-logic devices are turned on (except for the Liquid Volume Regulator)

_Before Pressurization_

3. Turn on the Fern Harvest IC
4. Assert that the IC Setting equals 1
5. Turn on the Fern Population IC
6. Assert that the IC Setting equals 0
7. Assert that the Liquid Volume Regulator setting matches the targeted fill level.
8. Turn on the Crop Distro IC
9. Assert that the Splitter Setting equals 9
10. Turn on the Crop Manager IC
11. The LArRE should take two full laps around the railway
12. When the LArRE stops at the docking station, assert that:
    - Crop Manager IC setting equals 4 (Plant Crop)
    - Splitter Setting equals 0

_After Pressurization_

13. Turn on the Liquid Volume Regulator
14. Assert that the Fern Population IC setting is greater than 0
15. Insert plant into import chute.  Assert plant is delivered to one of the export chutes
16. Insert seed into import chute.  Assert that seed stays in the vending machine.  If only seeds are available, the operator can manually vend seed to activate the Plant Crop stage.
17. Assert that the Splitter Setting reflects the number of stacks that passed through Mode 0 and the current Mode changes to 1
18. Verify that LArRE
    - Inserts the number of plants that are less than or equal to the target population.
    - Extra seeds are delivered to the vending machine
    - Extra plants are delivered to distribution
    - Any material that the LArRE returns is in excess to the crop's population requirements

### Ventilation

1. Turn on the VENT power network
2. Begin pressurization by filling the room with around 85 kPa oxygen.
3. Turn on the Ventilation IC
4. Assert that the Carbon Dioxide vent fills the room to around 100 kPa when pipe temperature > 293.15 K
5. While the room composition has less than 15.6% carbon dioxide and the room pressure > 97 kPa:
   - Gas enters the exhaust vent one batch at a time
   - Only oxygen is introduced to the oxygen supply line
   - Max 1 atmosphere of CO2 gas in the CO2 liquid line
   - No liquid remains before the next batch is added
