### Coupling volumetric maps

### Surface projection maps

### Coupling surface maps

### Group level analyses

## GLM for Age & Sex Effect
#### Scripts
GLM analysis scripts: `/data/jux/BBL/projects/coupling/imcoScripts/fsGLM/*Cbf.sh`
* Note: these scripts require setting some paths & parameters, as well as the model of interest:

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

Design matrix script: `/data/jux/BBL/projects/coupling/imcoScripts/fsGLM/designMatrix.R`
* this R script is called by the GLM analysis script to create the design matrix file required for the freesrufer `mri_glmfit` command

#### Output
LH Alff-CBF: `/data/jux/BBL/projects/coupling/fsGLM/lhAlffCbf`
RH Alff-CBF: `/data/jux/BBL/projects/coupling/fsGLM/rhAlffCbf`

LH Reho-CBF: `/data/jux/BBL/projects/coupling/fsGLM/lhRehoCbf`
RH Reho-CBF: `/data/jux/BBL/projects/coupling/fsGLM/rhRehoCbf`
