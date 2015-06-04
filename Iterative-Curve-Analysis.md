This analysis method will calculate all the deflections for a temperature differential between -0.1 deg F and -50.0 deg F. Then, using the actual beam deflection profile as a reference, the program will find the temperature differential that is the closest match. The closest match is determined by calculating the root mean squared error (RMSE) of each deflection profile.

## Radius of Curvature
This is the radius of the curve that comprises the actual deflection profile.

## Center Deflection
This is the absolute deflection of the center of the beam. This is needed to establish a reference point for the calculation of the profile. Without this value, the actual deflection profile will be one that has zero deflection at the center of the beam and only increasing deflection moving away from the beam.

## Beam Thickness
This is the thickness, or height, of the beam in inches.

## Beam Length
This is the **entire** length of the beam in inches. The program automatically divides the length in half. Enter the full length of the beam!

## Beam Width
This is the width of the beam in inches.

## Modulus of Elasticity
This is the modulus of elasticity of the concrete in psi.

## Beam Unit Weight
This is the unit weight of the beam (concrete) in lbs/ft3. The program converts this value to lbs per unit volume of analysis automatically.

## Coefficient of Thermal Expansion
This is the coefficient of thermal expansion for the material. The program adds in the exponential 1E-5 to the input so typing in "1" yields 0.00001 in the program.

## Subgrade Stiffness
This is the k-value for the subgrade in units of pci.

## Points For Plot and File Name
The program will calculate the deflection for half the beam assuming symmetry. The number of points chosen will be the number of deflection points calculated for the half beam. The program does not automatically add a file extension to the input so one must be included if it is needed for post-processing.