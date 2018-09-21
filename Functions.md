# A list of functions and their inputs, outputs, and how they work

## Calculated Values
### recip_openingANDerror : Calculates the screen diameter and fractional error in reciprocal space
Inputs: Lattice constant, formatted data frame of raw data, opening size (screen diameter) in AU, error in the opening measurement

Outputs: Screen diameter in reciprocal space, error in the reciprocal screen diameter

Process: 
* Calculates the distance between lattice points (spacing) in AU
* Calculates opening size in reciprocal space
* Calculates error in the spacing in AU, then absolute error
* Propagates error and calculates fractional error in screen diameter

### spacing_calc : Calculates reciprocal spacing between measured points using specified fit direction
Inputs: list of electron energies, measured screen diameter in AU, formatted data frame of raw data, choice of direction (H/V/D), choice of camera (1 = g16, 2 = Old camera)

Outputs: Reciprocal spacing

Process:
* Calculates the measured spacing in AU
* Takes the ratio of spacing/opening in AU
* Using line fit, calculates opening in reciprocal space
* Calculates reciprocal spacing using ratio and reciprocal opening
 
## Line Fitting
### w_lst_sq : Weighted least squares line fit
Inputs: Reciprocal screen diameter and error, electron energy, square root of electron energy

Outputs: Slope and error, Intercept and error

Process:
* Calculates weights using error in screen diameter
* 
* 
## Spacing Calculations


## Error Calculations


