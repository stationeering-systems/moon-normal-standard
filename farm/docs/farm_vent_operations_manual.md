# FARM VENT - SYSTEM OPERATIONS MANUAL

## SYSTEM PURPOSE
Maintains atmospheric conditions to support optimal plant growth within the facility.

## FUNCTIONAL OVERVIEW
* Activates CO2 vent when
  * room pressure is below the minimum
  * carbon dioxide ratio is below target and room pressure is below maximum
* Activates Exhaust vent when
  * CO2 vent is not active
  * Exhaust vent pipe does not hold any gas
  * carbon dioxide ratio is below target and room pressure is above the minimum
* Activates Exhaust *pump* when gas present in the pipe is below target condensation temperature
* Activates Oxygen *pump* when carbon dioxide is filtered from the condensed mixture.  This is estimated based on the temperature of the gas cooled in the exhaust pipe.

## HARDWARE INTERFACE
* **d0:** Outward Vent (CO2)
* **d1:** Inward Vent
* **d2:** Exhaust Pump
* **d3:** Oxygen Pump

## CONFIGURATION PARAMETERS
| Variable             | Description                                        | Setting  |
|----------------------|----------------------------------------------------|----------|
| `CarbonDioxideRatio` | Minimum carbon dioxide ratio                       | `0.156`  |
| `MinRoomTemperature` | Minimum room temperature - K                       | `293.15` |
| `MidPipeTemperature` | Exhaust pipe temperature to clear oxygen pipe - K  | `244.7`  |
| `MinPipeTemperature` | Exhaust pipe temperature to clear exhaust pipe - K | `240.5`  |
| `MinRoomPressure`    | Minimum room pressure threshold - kPa              | `97`     |
| `MaxRoomPressure`    | Maximum room pressure threshold - kPa              | `100`    |