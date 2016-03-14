#Montgomery Modular Multiplier

##Design

We initially decided to use std_logic_vectors for out inputs and outputs, however we were having issues with the shift modules and the these types. We decided to move towards using std_numeric types and they are the ieee standards and reportedly have less issues with shifting. This required some more work on getting the correct type conversions working to use the shift_left and shift_right functions. We initially started using loops to get the operation to work, however this was unsuccessful due to loops in VHDL being parallel operators not sequential. We addressed this problem by using case statements and a "state" variable to ensure that the correct number of shift operations occur

###Issues