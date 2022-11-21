# Method 1: Relion-style paths.

This method works by creating a lot of symlinks to simplify the paths read by Relion. It really works!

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
# Generate per-movie star files.
csparc2star.py --movie --micrograph-path Movies/ P502/J616/J616_passthrough_exposure.cs MovieExport/Movies
# Compile a corrected_micrographs.star
mcstar.py -b 1 -ac 0.1 -cs 2.7 -kv 300 --apix 0.843 --nodw MovieExport/Movies/ MovieExport/corrected_micrographs.star
# Generate particle star file, with new micrograph paths.
csparc2star.py --inverty --micrograph-path MovieExport/Movies P502/J640_009_particles.cs P502/J640_passthrough_particles.cs Star/j640_export.star
# Copy the volumes needed for Postprocess (or use full paths).
cp P502/J640/J640_009_volume_map.mrc P502/J640/J640_009_volume_map_half_A.mrc P502/J640/J640_009_volume_map_half_B.mrc Maps/
cp P502/J640/J640_009_volume_mask_fsc.mrc Masks/
# Do relion_postprocess.
relion_postprocess --i Maps/J640_009_volume_map_half_A.mrc --i2 Maps/J640_009_volume_map_half_B.mrc --o PostProcess/j640/postprocess --molweight 480 --angpix 1.2645 --mtf_angpix 0.843 --auto_bfac --mask Masks/J640_009_volume_mask_fsc.mrc
# Now we can run Bayesian Polishing.
# The inputs are the particle .star file, the corrected_micrographs.star, and the postprocess.star.
```

# Method 2: cryoSPARC project paths

Here we try to use paths from within the cryoSPARC project. Seems to fail when Relion looks for micrographs and .star files in the same directory (even though the correct relative paths are available).

This might only be an issue because of mcstar.py not reading the real micrograph paths. Will revisit when mcstar.py call is eliminated or mcstar.py is made more sophisticated.

```
ln -s /path/to/cryosparc/P502 P502
mkdir -p Star MovieExport/Movies Postprocess/j640
csparc2star.py --movie P502/J616/J616_passthrough_exposure.cs MovieExport/Movies
mcstar.py -b 1 -ac 0.1 -cs 2.7 -kv 300 --apix 0.843 --nodw MovieExport/Movies/ MovieExport/corrected_micrographs.star
csparc2star.py --inverty P502/J640_009_particles.cs P502/J640_passthrough_particles.cs Star/j640.star
relion_postprocess --i volume_map_half_A.mrc --i2 volume_map_half_B.mrc --o PostProcess/j640/postprocess --molweight 480 --angpix 1.2645 --mtf_angpix 0.843 --auto_bfac --mask volume_mask_fsc.mrc
```