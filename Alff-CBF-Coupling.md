# IMCo ALFF-CBF Project

## Goal
Inter-model coupling between PNC ALFF and CBF images.

## Sample selection
Final sample: N = 882

RDS file: ```/data/jux/BBL/projects/coupling/subjectsLists/n882_alff_cbf_finalSample.rds```

Code: ```/data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/n882_alff_cbf_makeSample.R```

Exclusion criteria
* Missing ASL (24): ```/data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/aslDNE.csv```
* Missing ALFF (197): ```/data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/alffDNE.csv```
* ASL Exclude (93): ```/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/asl/n1601_PcaslQaData_20170403.csv```
* ALFF Exclude (478): ```/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/rest/n1601_RestQAData_20170714.csv```

## Processing
Wrappers: ```/data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/wrappers/```

Submit wrapper: ```qsub -q qlogin.himem.q -N c10s3i -V -o /data/jux/BBL/projects/coupling/logs/c10s3i_output.log -e /data/jux/BBL/projects/coupling/logs/c10s3i_error.log /data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/wrappers/wrapper_alff-cbf_size3_cohort10.sh```

Example imco call: 
```    
fls = list()
fls[[1]] = alffNorm
fls[[2]] = cbfNorm

    imco(files=fls, brainMask=maskImg, subMask=NULL, type="regression", ref=1, fwhm=3, thresh=0.005, radius=3, reverse=FALSE, verbose=TRUE, retimg=FALSE, outDir=outdir)
```

Example imco call notes:
* maskImg should also a nifti or path
* you probably won’t need the subMask argument unless you want to do testing on a subset of voxels in the brain mask 
* ref=1 means use ALFF as the dependent variable in the coupling regressions
* I usually specify the neighborhood using the radius argument which overrides fwhm and thresh
* reverse=TRUE will give you regressions of both ALFF on CBF and CBF on ALFF
* outDir specifies where to write the output images

## Output

ALFF-CBF maps: N = 1404
* Size 3: ```/data/jux/BBL/projects/coupling/alff_cbf/alff_cbf_size3_20180209/```
* Size 4: ```/data/jux/BBL/projects/coupling/alff_cbf/alff_cbf_size4_20180209/```

Merged maps
* Size 3: ```/data/jux/BBL/projects/coupling/alff_cbf/alff_cbf_outputMaps/n882_size3_beta1.nii.gz```
* Size 4: ```/data/jux/BBL/projects/coupling/alff_cbf/alff_cbf_outputMaps/n882_size4_beta1.nii.gz```