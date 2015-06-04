This analysis method is just to examine a single condition.

## Temperature Differential
The temperature differential is the difference in temperature from the top and bottom. A negative temperature differential means that the top is colder than the bottom. This type of differential will cause the beam to curl upwards. A positive differential curls downwards. **If you use a positive temperature differential, the program will not produce accurate results since it will detect the loss of contact too early and will not recover!**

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