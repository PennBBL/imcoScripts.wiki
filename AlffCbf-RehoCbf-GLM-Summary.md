## Group level analyses | Lauren Beard | 20180620

Note: This wiki is for alff-cbf and reho-cbf coupling glm information. These group levels analyses were run on the surface coupling alff-cbf and reho-cbf output. Please refer to this wiki for more general information on running a glm using freesurfer: [https://github.com/PennBBL/tutorials/wiki/FreeSurfer-Vertex-Wise-Group-Level-Analyses](https://github.com/PennBBL/tutorials/wiki/FreeSurfer-Vertex-Wise-Group-Level-Analyses)

### Scripts
Design matrix script: `/data/jux/BBL/projects/coupling/imcoScripts/fsGLM/designMatrix.R`
* this R script is called by the GLM analysis script to create the design matrix file required for the freesrufer `mri_glmfit` command

GLM analysis scripts: `/data/jux/BBL/projects/coupling/imcoScripts/fsGLM/*.sh`
* These scripts require FS version 6.0 in order to generate the z.mgh maps (z maps). It calls the `designMatrix.R` script to run the glm.
* These scripts require setting some paths & parameters, as well as the model of interest:

    Example paths:
    ```
    # Set directories 
    data=/data/jux/BBL/projects/coupling/subjectsLists/n831_rest_cbf_finalSample_imageOrder.csv
    scriptsdir=/data/jux/BBL/projects/coupling/imcoScripts/surfCoupling/groupAnalysis
    export SUBJECTS_DIR=/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53
    homedir=/data/jux/BBL/projects/coupling/imcoScripts/surfCoupling/groupAnalysis/lhAlffCbf
    ```

    Example parameters:
    ```
    meas=coupling_coef_alff_cbf.fwhm15.fsaverage5
    fwhm=15
    template=fsaverage5
    hemi=lh
    ```
    
    Example model (only change covariates of interest):
    ```lm='"~ ageAtScan1 + sex + pcaslRelMeanRMSMotion + restRelMeanRMSMotion"'```

### Output
#### Age, Sex, restMotion, and cbfMotion models output:
LH Alff-CBF: `/data/jux/BBL/projects/coupling/fsGLM/lhAlffCbf`

RH Alff-CBF: `/data/jux/BBL/projects/coupling/fsGLM/rhAlffCbf`


LH Reho-CBF: `/data/jux/BBL/projects/coupling/fsGLM/lhRehoCbf`

RH Reho-CBF: `/data/jux/BBL/projects/coupling/fsGLM/rhRehoCbf`

Power point of glm output: [Age & Sex effects (w. restMotion & cbfMotion)](https://github.com/PennBBL/imcoScripts/blob/master/alffCbf_rehoCbf_effects_20180607%20(1).pdf)
* example visualization command: ```freeview -f /share/apps/freesurfer/6.0.0/subjects/fsaverage5/surf/lh.pial:overlay=/data/jux/BBL/projects/coupling/fsGLM/lhAlffCbf/lh.n831.coupling_coef_alff_cbf.fwhm15.fsaverage5.ageAtScanmean_sex_pcaslRelMeanRMSMotion_restRelMeanRMSMotion.fwhm15.fsaverage5/contrast1/z.mgh```

#### One sample t tests
LH Alff-CBF: `/data/jux/BBL/projects/coupling/fsGLM/lhAlffCbf_oneSampletTest`

RH Alff-CBF: `/data/jux/BBL/projects/coupling/fsGLM/rhAlffCbf_oneSampletTest`


LH Reho-CBF: `/data/jux/BBL/projects/coupling/fsGLM/lhRehoCbf_oneSampletTest`

RH Reho-CBF: `/data/jux/BBL/projects/coupling/fsGLM/rhRehoCbf_oneSampletTest`