Welcome to the OcuMOL_Leap wiki! Insider knowledge for us cool kids...

## Note on PyMOL Stereo
stereo_shift is the separation between the two cameras observing the
image, expressed as a % of the distance from the objective.

stereo_angle is a scaling factor applied to the natural angular
difference which would occur between two eyes at that distance, both
looking at the objective.

Generally speaking stereo_shift is the main depth control parameter, and
stereo_angle should remain close to 2 in order to generate "correct"
stereo geometry.  However, adjusting stereo_angle can reduce ghosting
and change the apparent Z location of the objective.

Detting stereo_shift to zero makes you a Cyclops (you're basically
telling PyMOL that your eyes are superimposed).