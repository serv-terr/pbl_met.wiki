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

## Function `WaterSaturationPressure`

Estimates the water vapor saturation pressure in air from current temperature.

Call convention:

    Es = WaterSaturationPressure(Ta)

Input parameters:

* Ta: Air temperature (K)

Result:

* Es: Saturation vapor pressure (hPa)

Notes:

1. Value given by this routine is an "absolute" pressure, and then should be used only close to sea level. At altitudes much above sea level this value should be reduced accordingly to pressure lapse with altitude.


## Function `WaterVaporPressure`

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


## Function `RelativeHumidity`

Estimate relative humidity given wet and dry bulb temperature and pressure.

Call convention:

    RelH = RelativeHumidity(Tw, Td, Pa)

Input parameters:

* Tw: Wet bulb temperature (K)
* Td: Dry bulb temperature (K)
* Pa: Air pressure (hPa)

Result:

* RelH: Relative humidity (%)


## Function `DewPointTemperature`

Estimate relative dew point temperature given dry bulb temperature and relative humidity, using Magnus formula enhanced using Arden Buck equation.

Call convention:

    Dp = DewPointTemperature(Td, RelH)

Input parameters:

* Td: Dry bulb temperature (K)
* RelH: Relative humidity (%)

Result:

* Dp: Dew point (K)


## Function `WetBulbTemperature`

Estimate wet bulb temperature.

Calling convention:

    Tw = WetBulbTemperature(Td, RelH, Pa, RoughTol, FineTol, MaxIter, Method)

Input parameters:

* Td: Dry bulb temperature (K)
* RelH: Relative humidity (%)
* Pa: Air pressure (hPa)
* RoughTol: Optional; Maximum bracketing step error admitted on wet bulb temperature (K, default 0.1)
* FineTol: Optional; Maximum refinement step error admitted on wet bulb temperature (K, default 0.001)
* MaxIter: Optional; Maximum number of iterations (default: 100)
* Method: Optional; Method used for performing calculations (1:Standard (default), 2:Simplified - see R. Stull, "Wet bulb temperature from relative humidity and air temperature", Bulletin of the AMS, Nov 2011)

Result:

* Tw: Wet bulb temperature (K)

Notes:

1. The estimation is computed by solving the equation Delta(Tw, Td, Ur, Pa) = 0 for "Tw", where Delta = ESAT(Tw) - 0.00066*(1.+0.00115*(Tw-273.15))*(Pa/10.)*(Td-Tw) - (Ur/100.)*ESAT(Td). As "Delta" is not everywhere differentiable with respect to "Tw", for prudence a derivative-independent solver is used. Actually, a two-stage approach has been followed: in the first stage an initial rough bracketing of the solution is progressively made smaller by bisection method. In second stage, the final solution is found by secant method.
2. Usage: Rough and fine tolerances, "RoughTol" and "FineTol", are typically set to 0.1 and 0.001 respectively. In my feeling there is no real need to change them, so I made both parameters optional with appropriate defaults. But on occasions you may want to experiment with different values. In this case, you should ensure that RoughTol << FineTol. I recommend the fine tolerance to be some orders of magnitude smaller than the rough tolerance; the smaller the rough tolerance, the higher iteration count will be in bisection phase (which is more robust than secant method, but less "efficient", in the sense convergence is slower).
3. Motivations and whys - I've chosen a two-staged approach in which first is bisection because this algorithm is sturdy, although possibly inefficient. As "Delta" is a monotonically increasing function, but with one essential discontinuity at 0 °C (just where we need it the most) I preferred this approach to bracket the solution to a tiny interval so that the chance of finding adverse effects due to the discontinuity are minimized. Once the search interval is well reduced the final solution is found by secant method, more efficient but somewhat less robust than bisection. That "Delta" is really increasing with "Tw" you can check on yourself by direct inspection or testing (I've used both). Anyway, monotonicity of "Delta" is essential for this routine to work as intended.
4. Note about Stull method - As you can see I've implemented Stull's new simplified method (non-default parameter Method==2). Then I've tested it, and found it to depart quite significantly from the true value; on occasions I've noticed the predicted wet bulb temperature to exceed dry bulb, which cannot be for physical reasons. Investigations should be performed to check where is Stull method best suited. I guess the range will depend on pressure being close to reference value.


## Function `SonicTemperature`

Estimate sonic temperature given wet and dry temperature and air pressure.

Calling convention:

    Ts = SonicTemperature(Td, Ur, Pa, RoughTol, FineTol, MaxIter, Method)

Input parameters:

* Td: Dry bulb temperature (K)
* RelH: Relative humidity (%)
* Pa: Air pressure (hPa)
* RoughTol: Optional; Maximum bracketing step error admitted on wet bulb temperature (K, default 0.1)
* FineTol: Optional; Maximum refinement step error admitted on wet bulb temperature (K, default 0.001)
* MaxIter: Optional; Maximum number of iterations (default: 100)
* Method: Optional; Method used for performing calculations (1:Standard (default), 2:Simplified - see R. Stull, "Wet bulb temperature from relative humidity and air temperature", Bulletin of the AMS, Nov 2011)

Result:

* Ts: Sonic temperature (K)

Notes:

1. Routine `SonicTemperature` must compute wet bulb temperature estimate prior to compute the desired sonic temperature value. The most apparent consequence is tolerances and method are necessary too. The second effect is the resulting estimate, based itself on estimates, may be quite poor. See notes for `WetBulbTemperature` for clarifications.