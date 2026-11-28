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

### Solar
- **Production:** `sensor.total_pv_generation` - Total solar generation
- **Forecast:** Forecast Solar Integration (45° declination, 170° azimuth, 2x arrays)

### Utilities
- **Water:** `sensor.water_meter` - Water consumption (m³)
- **Gas:** `sensor.gas_verbruik` - Gas consumption (m³)

## Device Consumption
- **Slim stopcontact (TP110):** `sensor.slim_stopcontact_huidig_gebruik` - Real-time power (W)
  - Used for load-shifting when grid export > 1500W

## Notes
- All tariff-based sensors needed for proper cost tracking with time-of-use pricing
- Multiple sensors per flow type maintain accuracy of Dutch/Belgian energy accounting
- Energy configuration stored in `.storage/energy` (not version-controlled for security)
