# Overall module contents

Module "Psychrometry" is the pbl_met repository for procedures quantifying relationships among temperature, water vapor contents, and other related quantities.

Psychrometry module contains the following procedures:

* `WaterSaturationPressure`: Function - Saturation vapor pressure at a given temperature
* `WaterVaporPressure`: Function - Water vapor partial pressure
* `RelativeHumidity`: Function - Relative humidity
* `DewPointTemperature`: Function - Approximate dew point temperature
* `WetBulbTemperature`: Function - Wet bulb temperature estimate, given dry bulb temperature, relative humidity and pressure
* `SonicTemperature`: Function - Estimate ultrasonic temperature given dry bulb temperature, relative humidity and pressure

Individual functions are described in following sections.

# Description of individual procedures

## Function WaterSaturationPressure

Estimates the water vapor saturation pressure in air from current temperature.

Call convention:

    Es = WaterSaturationPressure(Ta)

Input parameters:

* Ta: Air temperature (K)

Result:

* Es: Saturation vapor pressure (hPa)

Notes:

1. Value given by this routine is an "absolute" pressure, and then should be used only close to sea level. At altitudes much above sea level this value should be reduced accordingly to pressure lapse with altitude.


## Function WaterVaporPressure

Estimates actual water vapor partial pressure given wet and dry bulb temperature and pressure.

Call convention:

    Ew = WaterVaporPressure(Tw, Td, Pa)

Input parameters:

* Tw: Wet bulb temperature (K)
* Td: Dry bulb temperature (K)
* Pa: Air pressure (hPa)

Result:

* Ew: Water vapor partial pressure (hPa)

Notes:

1. Value given by this routine is an "absolute" pressure, and then should be used only close to sea level. At altitudes much above sea level this value should be reduced accordingly to pressure lapse with altitude.


## Function RelativeHumidity

Estimate relative humidity given wet and dry bulb temperature and pressure.

Call convention:

    RelH = RelativeHumidity(Tw, Td, Pa)

Input parameters:

* Tw: Wet bulb temperature (K)
* Td: Dry bulb temperature (K)
* Pa: Air pressure (hPa)

Result:

* RelH: Relative humidity (%)


## Function DewPointTemperature

## Function WetBulbTemperature

## Function SonicTemperature