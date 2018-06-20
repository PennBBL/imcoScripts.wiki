## Alff-Cbf and Reho-Cbf Coupling

Note: both volumetric and surface coupling are discussed in this wiki. Volumetric coupling is carried out using Kristin Linn's imco package and results in `nii.gz` output. 

### Volumetric

### Surface

**Surface projections**

Surface projections are carried out using freesrufer version 6. Please refer to this wiki for more information on surface projections: [https://github.com/PennBBL/tutorials/wiki/3D-Volume-to-Surface-Projection-(FS)](https://github.com/PennBBL/tutorials/wiki/3D-Volume-to-Surface-Projection-(FS))

_Code_: `/data/jux/BBL/projects/coupling/imcoScripts/surfProjection/*`

_Output_
* Alff: `/data/jux/BBL/projects/coupling/surfaceMaps/alff`
* Reho: `/data/jux/BBL/projects/coupling/surfaceMaps/reho`
* Cbf: `/data/jux/BBL/projects/coupling/surfaceMaps/cbf`

**Surface coupling**

Surface level coupling is carried out using freesurfer and results in surface (`.mgh`) and text (`.asc`) output. These are organized by hemisphere within each coupling directory. Please refer to this wiki for more information on surface coupling: [https://github.com/PennBBL/tutorials/wiki/Surface-Coupling](https://github.com/PennBBL/tutorials/wiki/Surface-Coupling)

_Code_: `/data/jux/BBL/projects/coupling/imcoScripts/surfCoupling/R`

_Output_
* Alff-Cbf directory: `/data/jux/BBL/projects/coupling/couplingSurfaceMaps/alffCbf/`
* Reho-Cbf: `/data/jux/BBL/projects/coupling/couplingSurfaceMaps/rehoCbf/`