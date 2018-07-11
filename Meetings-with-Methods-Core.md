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
** Papaya (the online tool for coregistration checks) is currently underdevelopment and the completion date is unknown. There is room to utilize it during this testing phase, and work together to improve it prior to it's roll out. 
*** In order to use the tool, need to make sure that the structural and functional images are in the same space.
*** For Papaya to work, images have to symbolically links in the same folder that papaya is. Then one can run the script that overlays functional of the structural. 
*** Alternatively, since the script script to place structural and functional can be run at the command line, can also overlap functional over structural using FSLVIEW and modify the overlay's color. Making it easier to identify egregious errors. But FSLVIEW is slower than papaya.
*CheckWarp: Checks how well structural get aligned onto the template/MNI space. 
* **Motion**: The MotionSummary script produces a summary file. This file includes mean and max, per subject/run (depending on assignment in script) in a single CSV file. By setting a maximum %%mm threshold, can exclude and/or censor frames -- these values will depend on the FD value assigned in the script. 
**For runs/participants will have to consider how many frames were censored and % of data remaining, to evaluate whether participant should be retained/excluded in subsequent analyses. 
**There is also an FD outliers file, can use as extra regressor in the first level modeling, to remove any effects uniquely attributable to those bad time-points/frames. 
**[If interested] can also view motion for each run by opening the **prun_01.nii** or **run_01.nii** using fslview command in the VNC viewer. Once open, the reel button along banner will activate the run mini-movie that will loop and show movement from time-to-time.
> Mike mentioned that they mainly run the motion summary, checkreg and checkwarp, as their large N's (>400) reduces the other noise. **But others also check...**
* **Intensity Change**: By running _function check frame_, similar to motion summary, it checks the intensity of the image at every time point and how it changes (intensity effects). In most cases, intensity spikes are related to motion.
* **ROI Checks**: Some areas like the orbital frontal & inferior temporal regions suffer loss in the skull stripping process (particularly in the orbitalfrontal sinus regions). In light of this, it's important to consider the coverage of the ROI's in interest. This can be done in multiple ways, but the method Dr. Hyde's lab uses a % threshold of coverage to decide excluding/including participants. 
** After normalization, can create ROI's and measure the $ of voxels above a low-signal threshold -- which is an estimate of what you think the minimal brain signal is. SPM takes the mean across the entire image, if something is less than 80%%, it considers it not brain... which may be too strict (these intensities will change per subject). 
** At the first level, SPM generates a brain mask based on the set threshold, so for this metric, one can look at the # of voxels in the brain mask and the ROI--informing % of voxels in the brain.
*** For these ROI assessments, it's important to incorporate it into the initial review of the data. After scull/before scull stripping, determine whether there is too much (taking away brain) or too little (leaving in eyes) skull-stripping occuring
*** For the most part, MethodsCore doesn't have the same issues as FSL bet scull stripping, and largely the segmentation toolbox works quite well.

## Scripts to create
* **Get New Scan**: Bennet has **finished the script**, but as it still requests a password (which Bennet has). Bennet will talk to MRI lab to determine if he can add code to circumvent this problem.
** For the SSH keys, there should be a way to run the rsync command that will not prompt the password -- which will require moding the _$from_dor$(ssh $server..._ and _$rsync -av fmriuser@$server sections of the script_ .
* **work_dir script**: Should be fully functional **[completed]**.
* **Meeting set with Kristin on June 5th to see her script for confirm files exists and appropriate information is where we think it should be**
* **E-Prime edat file script**: The long format is feasible to create and use in MethodsCore. There will be a column for each way you want to model (anticipation, cue, feedback, etc), then for each there will onsets times in a column. We just have to provide the script which onsets to use (e.g., anticipation or cue).
** Since the text file created contains the same information as the edat file, but it is difficult to read -- as it is in an XML hierarchical format. 
** Python & R has methods to convert E-Prime edat files to CSV, which then can be put into a master CSV file with the appropriate columns.
*** Can have as many headers you want, just need a # in front of them. For for a header row, at the beginning of the first column we'd need to add a # (not needed in each column).
*** The script to convert this information and compile it for all participants should be pretty straight forward.
> To help facilitate the process for the edat script: _Provide Mike A. w/ some edat output and test files for a couple of subjects, include a description of the task.
*** [NOTE] The columns i edat files shouldn't be changing _unless_ versions of E-Prime cor the tasks have changed. For the earlier participants, will want to compare E-Prime 2 vs E-Prime 3. [Remember] to subtract the scanner prep time for every subject **[Script completion ETA depends on when information is provided. Shouldn't take too long to create]**


***
***
# **Tuesday, May 29, 2018**
### First Level
*** E-Prime edat file**
* * When extracting data for blocks, double check that your are readings things within the bounds of start/end. Make sure that blocks start/end on appropriate rows.

### Motion Summary Template
* **Methods Core MotionSummary script**
** With respect to LeverArm and FDLeverArm values in the template... these largely go unchanged. Power 2011 introduces the framewise displacement. They essentially convert rotations to some measurement of distance... they assume a 50mm sphere, then translate the degree of rotation based on the movement on the surface of a sphere. Then summarize all of those rotational movements into a single number

* **FDcriteria: **
* * In resting state data, .2mm is really common due to the effects of movement on resting state.
* * * Currently, resting state analysis use the tool 'AROMA' to denoise the data. Which largely removes most of the motion from the signal. Generally people use a cut off of .5mm
* * Since task data generally has higher motion, we typically see higher cutoff FD values equal or greater than .5mm
* * Motion is important to pay attention to in multi-band and high-TR acquisitions. You will generally see respiration fluctuations that will appear like motion... this can be evidenced by zooming in on the PDF plots produces-- there will appear a pattern of spikes. This doesn't sound bad, but it's large enough to cause a lot time points censored when running an FD of .2mm
* * * Currently, there isn't an easy way to deal with it. One group identifies the respiration frequency in the data, then filters their motion parameters before running the motion summary script to calculate what to censor.  
* * * * generally, people just increase the motion parameter to reduce number of things censored due to respiration**
* * * It's generally not common to censor task data, as it is less of a problem in a task conditions. Yes, it adds noise, so it will reduce the power to detect differences. However, unless motion is correlated with condition A & condition B, there is less of a concern with censoring moderate motion... it's only of concern when motion becomes large.
* *Censoring after/before a particular time is less used now. Due to temporal smoothness of the data and autocorrelation, people censored before and after. Generally this is no longer done, as it results in losing increased amounts of data points and exclusion of subjects.

* **Output plot files** These will create files using original data which will be equivalent to a flex file provide by MRI lab
* * We are still not sure what the differences is between the way MRI and SPM acquires these. It was recommended that the difference is the referenced slice. But still unsure if its a differences between framewise change vs absolute change? Mike A. will check and provide more information
* **Output Censor file**: this file is formatted as a signle column of 1's and 0's, used for resting state processing 
1. there are six columnbs based on translation and rotational movements. In the past, people have thresholded against mean or maximum threshold in rotations. Which is highly correlated to FD, as it is the combination of the two
1. pre colums are from the data, the post columns are after assuming diff censored parts of the data. May not not serve a purpose
1. superTresholdFD is the # would be thresholded
1. scrubRatio, total thresholded

* * If there are mulptiple runs, and it is set to one, it will have on line of output for each run. Otherwise it will have 1 for each subject and average the runs
> if concerned about summary metrics of motion across subjects, run on the AVERAGE. If concerned about difference across runs, look at ACROSS runs

script, which requires the 1 column (equal frame displacement threshold [ 0 = include; 1 = don't include, most likely)
* * * will need to adjust restingstate_c.csv in the template based on purpose, task vs resting, etc.
* * * indicate whether using SPM preprocessed data or mri lab. If SPM = 1, using the rp_run##.txt prealignment output from spm
* * * The ex. restingstate_c.csv file is used to determine to exclude/not exclude, can also use the meanFD as covariate
* * * If going to censor, use the FDoutliers.csv files that is produces in e.g., func/faces/run_01 folder.
***
***

# **Tuesday, June 5, 2018**
Met with Bennet, Mike & Kristin from psychiatry to review quality check scripts established by Kristin and their lab to use on their data. Review applications that may be applicable to AHRB's dataset. 

## Kristin:
Has a QC script that checks data that is downloaded. But also checks for many other things 
Does a word count for the files. It is just a count of the number of subject directories. 
Has raw data subject folder, creates symlink. Raw data is untouched. 
Does the QC as soon as it is transferred.
They do the QC before they preprocess files 

Data is downloaded, then…
It is a 8 step process. Can be done each individually, or can be done all in one.
1.	Writes a raw text reference path. It is using relative paths. This is to confirm raw paths. Sometimes things have to get appended. Because sometimes the overlay construction can come out bad, so the scanner tech may do another anatomy scan, so might end up with multiple anatomy file. At this step can select the official one. 
2.	A check of number of slices, or number of volume. Bennet recommends, just have a warning if these numbers are incorrect. This script actually stops if something is not write. 
3.	Creates plots of PDFs. Plots of movement. Eye ball if okay. It outputs the max and mins, and will tell you if it cross their movement threshold
4.	FLS check. Checks the T1 overlay. Checks functional. But this is before anything has been done to it. This is just to make sure nothing is weird before you even preprocess
5.	If you find a particular data (DTI Run 3), it gets deleted as a raw path.
6.	Origin Reset step. This is done if the origin is not the center of the brain. It just calculates it and sets it. This messes up with registration. 
7.	One subject might have multiple scan, so it becomes a matter of defining the symlink to include which information from which scan. It define that good paths, that would be need for the preprocessing stage. Sets up the preprocessing directory 
8.	Slide note: Using the touch to indicate when a file was last modified. The touch creates a file to indicate what steps have been completed. Step 8 establishes symlink. 
At each step it ask if you want to continue 
9.	Step 9 actually kicks off the preprocessing stuff.


***
***

# **Tuesday, June 12th, 2018**
Discussed next steps for using edat files and troubleshooting poor functional files for task data

## Adding Personnel
* Previously Bennet sent email re: users for ahrb-data group. Wondering if the following were added:
* * Requested to add: Christine Wagner | chriswag | chriswag@umich.edu & Caroline Scheuing | cesc | cesc@umich.edu
* * * > Users have not been added yet

## edat Script follow-up
* There is no way to read edat programmatically, but each edat comes with a txt file. The R packages/python read the .txt/edat file. There is a way to go into the GUI to export the edat in CSV. Since unable to easily combined, recommended to send mail to support staff at e-prime, ‘Is there a program that can run convert the edat to csv, that way we can do it quickly/easily for a large # of subjects. They may have it. They may not. So they can point to the appropriate section.
* Then can use awk to delete certain columns, then subtract the prep time data. 
* If can use CSV, creating script will be easy. Before starting, make sure all necessary columns are known 
* * Send edat + .txt file for some subject + what columns to keep/which NOT to keep.
**  Mike can look into doing it in R. Send to NII help.
**  Pick one from beginning and end, to confirm no significant changes occurred in e-prime.
**  Programmatically check e-prime header rows, to make sure they’re all the same… sometimes extra column of data is inserted, throwing the others off by one.

> During week following meeting, Josh Hatfield learning how to merge the edat files and export as a SINGLE .csv file

## Sent preprint paper re: physio motion filter by Fair et al., pertaining to correcting respiratory artifacts in MRI head motion estimates
* Authors discussed how in multi-band data respiratory artifacts are an issue, which can cause an unnecessary number of ‘exclusions’. Their filter is supposed to significantly clean this data for those artifacts
* * Mike suggested it sounds like they’re doing something similar to filtering motion estimates themselves, to remove that frequency from the data. 
* * * Does it get applied to the data before it is converted to the image or not? Some claim the better success occurs in physio correction in k-space, before it is converted to the image. Done at the magnetic response, than the geometric image.
* * * Since multi-band is regular EPI, can potentially use the code. 
* * * Potentially look for code or inquire about its availability. 

## Follow-up on pre-processing based on Kristin's talk: 
* Kristin ran her motion script prior to preprocessing. Should we do the same? Will methodscore motionsummary be adequate?
* * **Don’t exclude prior** to preprocessing – do the exclusion afterwards. This will avoid complicated selection logic. Will keep the pipeline simple and the decision criteria applied independently. 

## Renaming work_dirs for missing data
>Change the folder name – don’t need to bother change the file names within it. 

## Image quality: run files
1. **Minor ghosting** – the ghosting doesn’t appear to overlap, but can it? – _every image will have it to some degree. What we have is minimal -- not an issue_
2. **Signal drop-out** – _Can talk to Scot & Kirsanne about signal dropout. _
3. **Odd PFC loss** – Odd lost signal that are uneven. _Can at times be related to issues of air/csf differences_
4. **Bad brain shape **– is of reconstruction? _Check structural – since structural is okay. Talk to Scot or Krisanne about FM correction script or have it done. _
> Krisanne is currently running fieldmap correction script on runs
5. **Odd flare—what’s excessive?**_ A portion of flares can be fixed by iterative reconstruction. But some can be due to the distortion between the face and code direction along the Y-axis – which can be partially helped with fieldmap correction._
> Fieldmap corrections being applied. Iterative reconstruction is not possible on multi-band data
i.	Can data have the fieldmap corrections applied? Or we can get the script to do it (SPM script): Krisanne said she could share the package for fieldmap correcting


***
***

# **Tuesday, June 19, 2018**
Things to do upon receiving corrected folders/files
1. Check all run_##.nii files
1. Conduct preprocessing
1. check warping and coregistration
1. Run motion summary script

*Note: The dims at UM acquisition represent Dim1 = x-axis, Dim2 = y-axis, Dim 3 = z-axil, Dim4 = total volumes. pixdim1 - pixdim 3 = voxel 2.4 x 2.4 x 2.4, pixdim4 = TR> The UM lab collects axial

### Motion
Can elect to censor at first level or add motion parameters as regressors at group level. Many prefer not to censor at task. If the task is dependent on fast response correct/incorrect, if there are small number of trials and you censor those out, you may significantly reduce power.
### Reviewing after first level script
Mike suggested he rarely looks at the output at the first level, unless there are issues at the second level. At the second level, SPM creates a mask of the analysis, that only considers voxels that are non-zero. Even if a subject has a single voxel missing, it masks it out (to not have to adjust voxels).
* If at the first level there is bad signal level with a participant, there could be an entire brain or brain region missing. If the mask at the second level looks okay, then you're probably okay. If there are big chunks missing, going back to the first level and reviewing particular subject masks is best... _these errors genereally occur due to bad co-registration (so can review check reg and check warp)_
> Per Dr. Monk (**July 06, 2018**), this masking of voxels can be good or bad. Specifically, since the Amygdala has a tendency of signal dropout, if one participant has only 40% coverage on the amygdala, the final mask will only create a mask for those voxels in the lowest 40% subject. This reduces the amygdala coverage from the preferred 70-75% Dr. Monk likes to see. Dr. Monk's alternative preprocessing, prevents this from happening. But he said this can be good or bad... In **multiband, we should be getting smaller voxels**, so increased specificity. In other words, we should be getting more voxels for an ROI, but should see the 70% in the amygdala

First level produces a residual image... but Mike rarely looks at these unless there's a problem in the second level. If a subject passes checks along the way, if the person results look weird, it could just be a weird person. Generally, look at first level results and cosntrast when doing subject specific analyses.

### Methods core options:
1. Can create mask for ROI and run it for that ROI (second level)
1. Alternatively can run for whole brain, then open results in SPM and indicate whether you want to mask the results
1. When bringing up results in SPM, can also do small volume correction, and give it multi-voxel correction in an ROI
1. When opening in the group (second level) results, this is almost the same, but slightly different as you're averaging across masks. In methods core there is an extract script, by giving it an ROI and point it to second level, it extracts and gives you averages of an ROI. You can use these values to test in SPSS or R separately. 

### Second Level
At the second level, add the mean FD value (FD average across the subject) from the motion summary output and use it as a regressor.



***
***

# **Tuesday, June 26th, 2018**
Review uprun files and methods core issues...

## Issue with writing anatomical output in work_dir
The preprocessing script uses the anatomical files symbolic links, but errors in the 'writing' stage. Error: no write permissions.
Since we created symbolic links in work_dir that point to archive_dir, the files created by script use archive_dir write permissions, preventing writing files. 
* Mike will take a look at how methodscore performs this... currently MethodsCore is copying it as  alink rather than a file, which is what it should be doing.
* Since the write permissions were removed for test subjects in the archive_dir, the methods core overwrote the anat headers. If things are done properly, nothing should  be written to the original file..
* * To get around it for now, in the work_dir, make the anatomy file as the original rather than symbolic links

## Storage space
* gzip p files, it'll save some space... not a lot, but a few GB's.

## First level template
If we want to do censoring, we would uncomment and point to the fdoutliers file, which is the output of the motion summary script. This censoring is at the first level, which is removing individual times points. Alternative to the second level which regresses the means.
* IF CENSORING in TASK: use a more liberal FD threshold, e.g., .9. If censoring, change the motion threshold to .9 in the motionsummary script. At the second level do mean FD to include nuisance regressors.


***
***

# **Tuesday, July 3rd, 2018**
Additional columns in first level to contrast cue, aniticpation, probe and/or consumption

## First Level set up
To add additional column contrasts in methods core, would need to add additional value to condition, onset and duration columns. The script goes through the values sequentially. Allowing you to point to multiple columns.
> example:
> Condition [1 4 7]
> Onset [2 5 8]
> Duration [5 6 9]
Using the above, the script will go through the conditions from column '1' using onset column '2' and duration column '5' from the behavioral data file. Thereafter, it'll proceed to use condition column '4', onset column '5', duration column '6', etc. 
**Importantly**, the conditions need to be ordered sequentially. If condition column 1 has condition values 1-5, condition column 4 should have values 6 to _n_, and condition column 7 _n _to _n_. These conditions will be added to the conditions in the model, in the numbered order they are listed in the columns. If there are 1-12 conditions, you will have this 12 conditions items in the list and then 12 zero's in the contrast -- turning on and off for respective contrasts.

### Contrast for Reward
[Reward Hit - Reward Miss] - [Neutral Hit - Reward Miss] == in the contrast this will be, RH RM NH NM ~ 1 -1 -1 1

### contrast for most robust signal, can contrast average over columns to give average outcome phase activation, which will be more response
e.g. .2 .2 .2 .2 .2


***
***

# **Tuesday, July 10th, 2018**
Reviewing file definition, use of parameters, coreg and checkwarp issues and second level.

## File definitions Clarifications
The subject folder contains a mean_uprun##.nii file and a uprun_##.nii file -- what is the difference?
* The **mean_uprun_##.nii** is the average of the image of the run. Used in coregistration, it is averaraged over time, so the edge of the image and the structural show up a bit better in the function.

## Motion Summary script Clarifications
1. **rp_prun##.txt file**
* All participants have a rp_prun_##.txt file which contains the six motion parameters. The participants that have a 
rp_uprun_##.txt version, this is in error when the first preprocessing script realigned the images. The realignment 
was not necessary since the realignment is performed by MRI lab during their preprocessing.
1. What the values mean in the motion summary output CSV>
> For the second level regressor, should be using the FD pre column values. The censor volumnes and scrub ration could be included in the first level script, usually for resting state. See Siegle 2014 paper, as no consensus for task data exists [https://www.ncbi.nlm.nih.gov/pubmed/23861343]. If planning to censor, change FDcriteria to .9. As most people's minimal quality criteria is at least 3 minutes

## Normalization issues
Subj ***433 had an issue with warping, which was also present in the MID run 01/run 02 run_##.nii and uprun files. Mike wasn't sure how/why the issue occurred. Not sure if it can be resolved
Subj **3724 & ***3776 had some poor coregistration of functionals and structurals, where the MNI brain and anatomical normalized perfectly, but the run had activation/brain outside of the anatomical area.. the OFC extended downward, beyond where brain should be. Again, Mike was uncertain of the cause. Said would explore issue.

## Second Level

Second level is straightforward and as highlighted in the videos. 

* [Populating Template Second Level](http://youtu.be/KpPmwugQL8o?hd=1)
* [Description of Scan & Job Files](http://youtu.be/BRoU5Oc6IbE?hd=1)
* [How to perform T-tests](http://youtu.be/CU998Y-uBSg?hd=1)
* [Performing diff between multiple groups/means (ANOVA)](http://youtu.be/xiL0lzw-_48?hd=1)
* [Running Second Level Script](http://youtu.be/KpPmwugQL8o?hd=1)


