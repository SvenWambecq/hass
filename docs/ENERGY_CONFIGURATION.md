# Energy Dashboard Configuration

## Overview
Home Assistant Energy Dashboard configuration for home energy management with solar, battery, and grid tracking.

## Energy Sources

### Grid (Electricity)
**Import (Consumption from Grid):**
- `sensor.electricity_meter_energieverbruik_tarief_1` - Off-peak consumption
- `sensor.electricity_meter_energieverbruik_tarief_2` - Peak consumption  
- `sensor.buy_kwh` - Total bought from grid

**Export (Production to Grid):**
- `sensor.sell_kwh` - Total sold to grid
- `sensor.electricity_meter_energieproductie_tarief_1` - Off-peak production
- `sensor.electricity_meter_energieproductie_tarief_2` - Peak production
- `sensor.electricity_delivered_tariff_1` - Delivered off-peak
- `sensor.electricity_delivered_tariff_2` - Delivered peak

**Source:** DSMR 5B Smart Meter

### Battery
- **In:** `sensor.battery_in_kwh` - Energy charged into battery
- **Out:** `sensor.battery_out_kwh` - Energy discharged from battery
- **State:** `sensor.battery_state_of_charge` - Current charge percentage

The dashboard's **Automatic charging** toggle enables grid charging for a
battery buffer. It requests charging below 40% and clears the request at 50%;
when first enabled between those levels, it waits until below 40%. With solar
below the dashboard's selectable **Solar production limit (W)** (200 W by
default), charging starts after grid import stays below 1,000 W for two
minutes. It returns the inverter to general mode if import exceeds 2,000 W
for two minutes, solar reaches the selected limit, the battery reaches 50%,
the toggle is disabled, or a required power or battery sensor or the limit
becomes unavailable. A limit of 0 W prevents automatic charging. After an
import or solar interruption it can resume while the charge request remains.

At 20:00 the automation turns the toggle off and stops its forced charging.
The toggle can only be enabled between 06:00 and 20:00 and must be enabled
manually each day. Outside those hours, attempts to enable it are reversed.
The inverter's normal solar charging and battery discharge remain available.

The GoodWe force-charge power setting is 20%, as in the previous manual
control; actual charging watts should be checked on the inverter. The
automation only starts from general mode and tracks its own force-charge
requests; it does not stop independently started force charging. Its internal
helpers retain state across Home Assistant restarts so interrupted stop actions
can be retried.

### Solar
- **Production:** `sensor.total_pv_generation` - Total solar generation
- **Forecast:** Forecast Solar Integration (45° declination, 170° azimuth, 2x arrays)

### Utilities
- **Water:** `sensor.water_meter` - Water consumption (m³)
- **Gas:** `sensor.gas_verbruik` - Gas consumption (m³)

## Device Consumption
- **Slim stopcontact (TP110):** `sensor.slim_stopcontact_huidig_gebruik` - Real-time power (W)
  - Used for load-shifting when grid export > 1500W

## Capacity tariff estimate

The monthly peak chart includes a rolling estimate based on the current
month's peak so far and the previous 11 calendar months. It averages the
available monthly peaks and applies a 2.5 kW minimum to the result. If some
months are missing, it averages the available months; it cannot detect an
incomplete month's data. The current month's recorded peak may lag until
statistics are compiled. This is an estimate, not the billed amount in euros;
compare it with Mijn Fluvius, whose monthly minimum and billing rules may
differ.

## Notes
- All tariff-based sensors needed for proper cost tracking with time-of-use pricing
- Multiple sensors per flow type maintain accuracy of Dutch/Belgian energy accounting
- Energy configuration stored in `.storage/energy` (not version-controlled for security)
