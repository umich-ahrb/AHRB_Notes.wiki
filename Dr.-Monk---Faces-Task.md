# **Friday, July 7th, 2018**
Reviewing faces task

With respect to physio correction that Dr. Fair's group introduced, it is not a big deal in task data. As subtract is performed in faces/MID to garner activation. So it's not a huge problem -- but would still be good to do in time. It is vital for rsMRI

Dr. Monk's group has predominately used MethodsCore for rsMRI, as there was limited success for task data. Similarly, other groups have had issue getting a lot of activation.

### Faces task contrasts
Dr. Monk has had the most success comparing emotional faces [all] vs baseline.
* Since the faces are so brief, the effect is smaller in contrasts of faces (e.g., Happy > Angry)
* All Faces vs Baseline is preferred. Tyler (grad student) used this in her neuroimage pub. Leigh is also using this in her 619 of activation moderating DTI connect.

### MethodsCore
It was not created for task based items. In some cases affecting activation
Since MethodsCore uses SPM, there is an good/bad problem how SPM creates a mask. The bad: if the lowest subject only has 40% coverage of amygdala at first level, the group level will ONLY have the number of voxels associated for this area (40%) of coverage. It's good because it controls for comparing what is ONLY there for the group... but it is problematic due to some signal dropout, etc., and the variation affecting the group level outpu. 