## Convert cryoSPARC metadata to Relion STAR format

The first step is to convert the cryoSPARC metadata, in a custom .csv format, to the Relion STAR format. This may take a few minutes for large datasets, because the two programs use totally different 3D pose representations.

```
csparc2star.py cryosparc_exp_etc.csv from_cryosparc.star
```

If a single particle stack (.mrcs) file was referenced in `original_particles.star`, for example for use with Frealign, then we'll also need the path to this single stack.

```
csparc2star.py --data-path /path/to/original_particle_stack.mrcs ...
```

Note that absolute paths will probably work, but it's better to keep the Relion convention and use relative paths only. For example, if this file is in `Import/job005` in your Relion project directory, you'd use:

```
cd relion_project_directory
csparc2star.py --data-path Import/job005/original_particle_stack.mrcs ...
```

If you don't need to re-extract, you can stop here. If you plan on doing any processing that requires micrograph-level information - that is, micrograph names and particles coordinates - then continue on to the next section.

## Merge micrograph information with new STAR file

The second step is to merge the micrograph names and particle coordinates, from the original STAR file used to create the cryoSPARC dataset, into our new STAR file. The `star.py` tool will employ its "smart merge" capability to ensure the particles are correctly associated, even if the order has been changed.

```
star.py --copy-micrograph-coordinates original_particles.star from_cryosparc.star from_csparc_with_coords.star
```

The final star file - `from_csparc_with_coords.star` in the example - can now be imported back into Relion, and used for extraction of refined particles or other processing.