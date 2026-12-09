# (7) FARM ENVIRONMENT PROBE - SYSTEM OPERATIONS MANUAL

## SYSTEM PURPOSE
Monitors environmental conditions to ensure proper climate control for a standard greenhouse.

## FUNCTIONAL OVERVIEW
* Monitors thermal usage (if available)
* Monitors gas sensor readings

## CONFIGURATION PARAMETERS
| Variable                | Description                     | Setting          |
|-------------------------|---------------------------------|------------------|
| `MaxThermal`            | Max thermal utilization         | `0.5`            |
| `MinTemperature`        | Minimum temperature threshold K | `293.15`         |
| `MaxTemperature`        | Maximum temperature threshold K | `303.15`         |
| `MinPressure`           | Minimum pressure threshold kPa  | `90`             |
| `MaxPressure`           | Maximum pressure threshold kPa  | `101.325`        |
| `MinRatioCarbonDioxide` | Minimum carbon dioxide ratio    | `0.01`           |
| `ThermalMeter`          | label                           | `"ThermalMeter"` |

## SENSORS
| Device       | Label        | Purpose                                         |
|--------------|--------------|-------------------------------------------------|
| Gas Sensor   | <n/a>        | Monitors interior conditions                    |
| Logic Reader | ThermalMeter | Mirrors STS thermostat `Setting` (if installed) |

## ALERT STATES
| Condition          | Alert         |
|--------------------|---------------|
| Fire               | 37 (CRITICAL) |
| Contamination      | 37 (CRITICAL) |
| Low CO2            | 37 (CRITICAL) |
| Low Pressure       | 37 (CRITICAL) |
| High Pressure      | 37 (CRITICAL) |
| Low Temperature    | 37 (CRITICAL) |
| High Temperature   | 37 (CRITICAL) |
| High Thermal Usage | 27 (WARN)     |
