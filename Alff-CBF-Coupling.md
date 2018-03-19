# IMCo ALFF-CBF Project

## Goal
Inter-model coupling between PNC ALFF and CBF images.

## Sample selection
Final sample: 882

ALFF-CBF maps: 1404

RDS file: ```/data/jux/BBL/projects/coupling/subjectsLists/n882_alff_cbf_finalSample.rds```

Code: ```/data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/n882_alff_cbf_makeSample.R```

Exclusion criteria
* Missing ASL (24): ```/data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/aslDNE.csv```
* Missing ALFF (197): ```/data/jux/BBL/projects/coupling/scripts/alff_cbf_scripts/alffDNE.csv```
* ASL Exclude (93): ```/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/asl/n1601_PcaslQaData_20170403.csv```
* ALFF Exclude (478): ```/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/rest/n1601_RestQAData_20170714.csv```

## Processing
    fls = list()
    fls[[1]] = cbfNorm
    fls[[2]] = gmdNorm

    imco(files=fls, brainMask=maskImg, subMask=NULL, type="regression", ref=1, fwhm=3, thresh=0.005, radius=3, reverse=FALSE, verbose=TRUE, retimg=FALSE, outDir=outdir)

- maskImg should also a nifti or path
- you probably won’t need the subMask argument unless you want to do testing on a subset of voxels in the brain mask 
- ref=1 means use CBF as the dependent variable in the coupling regressions
- I usually specify the neighborhood using the radius argument which overrides fwhm and thresh
- reverse=TRUE will give you regressions of both CBF on GMD and GMD on CBF
- outDir specifies where to write the output images

## Output