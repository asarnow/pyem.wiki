# Table of Contents
+ [Method -1: Use cryoSPARC](#method--1-use-cryosparc)
+ [Method 0: Use Relion instead](#method-0-use-relion-instead)
+ [Export movies with csparc2star.py](#movie-export-with-csparc2star.py)
  + [Method 1: In a cryoSPARC project](#method-1-cryosparc-project-paths)
  + [Method 2: In a separate Relion project](#method-2-relion-style-paths)

# Method -1: Use cryoSPARC

A "reference-based motion correction" job has been introduced in cryoSPARC, which is similar to Bayesian particle polishing in Relion. Consider giving it a try!

# Method 0: Use Relion instead

The most surefire way to run Bayesian polishing is to use Relion's own motion correction implementation (aka RelionCorr).
**This is the only way to use local (patch) motion trajectories rather than whole-frame trajectories to initialize Bayesian polishing.**

 * Run Relion MotionCorr job using "Relion's own implementation"
 * Export particles with `csparc2star.py --inverty --flipy --strip-uid --micrograph-path <MotionCorr output dir>`
 * Extract these particles in Relion, import them to cryoSPARC, run a refinement (or refine in Relion, skip to PostProcess)
 * Optional: import MotionCorr micrographs to cryoSPARC and run Patch CTF, then use Patch CTF Extract to reset particle CTFs
 * Export this refinement with `csparc2star.py --strip-uid --copy-micrograph-coordinates <original export star>`
 * Post-process the refinement outputs
 * Run Bayesian polishing using the MotionCorr job, the final exported particle .star, and the post-processing output
 * Always run one extra round of 2D classification after Bayesian polishing
 * For me polishing usually improve the resolution by ~0.1-0.2Å over Patch Motion, but RelionCorr usually gives ~0.2Å worse resolution than Patch Motion

# Movie export with csparc2star.py

In order to export per-movie .star files, `csparc2star.py` has a new set of arguments.
 * `--movie` will output in per-movie .star files instead of a particle or micrograph star file
 * The output should be an existing directory instead of a .star file
 * If a .star file is given before the output directory, than an overall micrograph fill will be written as well
 * `--micrograph-path <path>` can be used to rewrite paths in the output files.

For example, this command will generate per-movie .star files in the directory MovieExport/Movies as well as a MovieExport/corrected_micrographs.star, all using paths into the original cryoSPARC project:

`csparc2star.py --movies P502/J616/J616_passthrough_exposures.cs MovieExport/corrected_micrographs.star MovieExport/Movies`

CTF parameters may not be stored in the same .cs file as the motion correction parameters, thus you may need to provide both an exposures.cs and the a passthrough_exposures.cs. Whichever has the motion correction parameters must come first on the command line. For my live exposure export jobs, the passthrough must come first, it has the motion correction information. You can figure out which files to use by looking for 'rigid_motion' on the exposure job output tab.

The micrographs.star file can also be created after the fact with `mcstar.py`.

## Method 1: cryoSPARC project paths

Here we use paths from within the cryoSPARC project. This is the simplest method as long we can reference files directly in the cryoSPARC project. It's suitable if cryoSPARC is installed on a workstation or if you own your own cryoSPARC project directories.

```
ln -s /path/to/cryosparc/P502 P502
mkdir -p Star MovieExport/Movies Postprocess/j640
csparc2star.py --movie P502/J616/J616_passthrough_exposure.cs P502/J616/exposures.cs MovieExport/corrected_mics.star MovieExport/Movies
csparc2star.py --inverty --flipy P502/J640_009_particles.cs P502/J640_passthrough_particles.cs Star/j640.star
relion_postprocess --i volume_map_half_A.mrc --i2 volume_map_half_B.mrc --o PostProcess/j640/postprocess --molweight 480 --angpix 1.2645 --mtf_angpix 0.843 --auto_bfac --mask volume_mask_fsc.mrc
# Now we can run Bayesian Polishing.
# The inputs are the particle .star file, the corrected_micrographs.star, and the postprocess.star.
```

Remember to run an extra round of 2D classification after Bayesian polishing!

## Method 2: Relion-style paths

This method works by creating a lot of symlinks to simplify the paths read by Relion. It's more complex than Method 1, but the paths are all contained within the project directory, and can use symlinks that point to any location. This method is suitable for a cluster installation where cryoSPARC projects are owned by another user or are treated differently from other use files.

```
# Make a new relion project dir (if necessary).
mkdir relion_project
cd relion_project
# Symlink your cryosparc project (or replace the below with full paths).
ln -s /path/to/cryosparc/P502 P502
# Make some directories to keep things organized.
mkdir -p Star MovieExport/Movies Movies Maps Masks PostProcess/j640
# Symlink the micrographs - Relion seems to look for them.
cd MovieExport/Movies
ln -s ../../P502/S21/motioncorrect/*doseweighted.mrc -t .
cd ../..
# Symlink the movies and gain reference.
cd Movies
ln -s /path/to/movies/*.tif -t .
ln -s /path/to/movies/GainRef.mrc -t .
cd ..
# Generate per-movie star files & corrected_micrographs.star.
csparc2star.py --movie --micrograph-path Movies/ P502/J616/J616_passthrough_exposure.cs P502/J616/J616_exposures.cs MovieExport/corrected_micrographs.star MovieExport/Movies
# Generate particle star file, with new micrograph paths.
csparc2star.py --inverty --flipy --micrograph-path MovieExport/Movies P502/J640_009_particles.cs P502/J640_passthrough_particles.cs Star/j640_export.star
# Copy the volumes needed for Postprocess (or use full paths).
cp P502/J640/J640_009_volume_map.mrc P502/J640/J640_009_volume_map_half_A.mrc P502/J640/J640_009_volume_map_half_B.mrc Maps/
cp P502/J640/J640_009_volume_mask_fsc.mrc Masks/
# Do relion_postprocess.
relion_postprocess --i Maps/J640_009_volume_map_half_A.mrc --i2 Maps/J640_009_volume_map_half_B.mrc --o PostProcess/j640/postprocess --molweight 480 --angpix 1.2645 --mtf_angpix 0.843 --auto_bfac --mask Masks/J640_009_volume_mask_fsc.mrc
# Now we can run Bayesian Polishing.
# The inputs are the particle .star file, the corrected_micrographs.star, and the postprocess.star.
```

Remember to run an extra round of 2D classification after Bayesian polishing!
