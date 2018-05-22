# **Tuesday, May 15, 2018**
First meeting with methods to discuss first script and data pulling questions
### First Level
* Discussed the error we were receiving when trying to run multiple MID runs using the first level script. Were unable to recreate the issue, but may be a result of the earlier permissions on the folder. Monitor accordingly.
### Get New Subjects
* Bennet recommended to keep processed data in a different folder than the first level and second level analyses. In other words, continue running preprocessing as we are doing, but keep the First Level files in the higher level folder, e.g., ahrb-data/work_dir/FirstLevel/$Subjects/
* Bennet will produce the script to pull the data from the MRI servers and put into the fmri-data folder with the read-only permissions. This script will also create the symbolic links in the ../ahrb-data/work_dir/ folder
* * This script will run and if interrupted, it will use the $rsync command to pick up where it left off. i.e., comparing the files on the MRI serve and AHRB server. If the specific file on the MRI serve is not newer than the AHRB server, it will pull the current information or do nothing (if data is not newer). Step 1) checks if exists, step 2) checks if serve file is newer, step 3) copies accordingly. 

### Scripts to Write
* Write scripts
* * Did we get the runs we expected to get?
* * Did we get tiles required?
* * Do the run header files have the correct TRs and volumes?

> Bennet recommended reaching out to Mannka@Umich.edu --> they have a script that they use for checking this information. Mann may be able to share the script used in their lab so we have a template to work off of for AHRBs file structure.
The files we want to confirm exist will depend on where we want to start from...
* We can start from the physioprocessed data (e.g., prun_02.nii), or the non physioprocessed data (e.g., run_01.nii). Bennet & Mike said the physioprocessed data should be fine. But we should still check whether **warm-up volumes are included or not included in the run & physio data files**. As this will affect processing steps.
> Nonetheless, generally want to confirm that P19456.7, (physio data:*_ECG.dat, *_resp.dat, *_trigECG.dat, *_TrigResp.dat), run_01.nii and prun_01.nii exist. Can recreate data from e.g. P19456.7 and physio data files.


***

# **Tuesday, May 22, 2018**
Met with Bennet & Mike to discuss aspect related to quality checks using MethodsCore and bash scripts, and Python/R script for converting EPRIME edat files --> csv --> one main file and it's use in MethodsCore Second Level Analysis. First 
## Quality Checks
What do MethodsCore grades mean in the output for the PreProcessing scripting?
* The values are produced using the **cat 12 toolbox** that is performing a bulk of the segmentation. 
** the decision is not entirely understood and is not well documented. But it uses an equation in the toolbox that assigns several metrics. 
> It was recommended that they are largely not referenced/used, as other quality check steps are preferred.
Preferably, checks should be performed using the scripts available w/ MethodsCore. 
* **CheckReg**: will check the alignment of the functional onto the structural. By using the viewer, can use the cursor to confirm that the there are no differences between the two windows at the crosshairs. Differences will indicate poor alignment of the structural and functional images




