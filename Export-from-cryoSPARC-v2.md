## Convert cryoSPARC metadata to Relion STAR format

The command

```
csparc2star.py cryosparc_exp_etc.cs from_cryosparc.star
```

will convert cryoSPARC metadata to the Relion STAR format.
This may take a few minutes for large datasets, because the two programs use totally
different 3D pose representations. More information for specific use cases may be found below.

***

##### Table of Contents
+ [Add particle extraction parameters](#add-particle-extraction-parameters)
+ [Add path for single-stack data](#add-path-for-single-stack-data)
+ [Understanding classification results](#understanding-classification-results)
+ [Why do Relion and cryoSPARC results look different?](#why-do-relion-and-cryosparc-results-look-different)

***


## Add particle extraction parameters

### Particles extracted in cryoSPARC

Certain parameters, including particle coordinates, are present in a separate .cs file
called a passthrough.

Use the `--passthrough` argument to give `csparc2star.py` access to these additional parameters.

### Particles extracted outside cryoSPARC

The `--copy-micrograph-coordinates` argument will merge micrograph names and
particle coordinates from the original STAR file used to create the
cryoSPARC dataset back into the converted STAR file.

```
csparc2star.py --copy-micrograph-coordinates original_particles.star cryosparc_exp_etc.csv from_cryosparc.star
```

The pyem `star.py` command

```
star.py --copy-micrograph-coordinates original_particles.star from_cryosparc.star from_csparc_with_coords.star
```

can also be used to do the same thing after the fact.

CryoSPARC may also replace imported particle paths with its own symlinks.
These can be reverted in a converted .star file using a command like:

```
sed -i 's/J9\/imported/Extract\/job010/g' <csparc.star>
```

The "smart merge" capability in pyem ensures that the particles are correctly
associated, even if their order has been changed or some particles have been removed.

The final star file - `from_csparc_with_coords.star` in the example - can now be imported
back into Relion, and used for extraction of refined particles or other processing.

## Add path for single-stack data

If a single particle stack (.mrcs) file was referenced in `original_particles.star`,
for example for use with Frealign, then we'll also need the path to this single stack.

```
csparc2star.py --data-path /path/to/original_particle_stack.mrcs ...
```

Note that absolute paths will probably work, but it's better to keep the Relion convention
and use relative paths only. For example, if this file is in `Import/job005` in
your Relion project directory, you'd use:

```
cd relion_project_directory
csparc2star.py --data-path Import/job005/original_particle_stack.mrcs ...
```

## Understanding classification results

By default, particles are assigned to their maximum probability class.

Using `--minphic T`, particles with class membership probability less than
the threshold T (a value between 0 and 1) will be dropped from the output.

Adding `--keep-bad` will assign these "low-confidence" particles to class 0,
a dummy class incompatible with Relion, instead of dropping them from the output. 

**The default in cryoSPARC is different**, and is equivalent to `--minphic 0.9`.

## Why do Relion and cryoSPARC results look different?

**2D**
* During 2D classification w/ alignment the angles, shifts and classifications from cryoSPARC are not used (only selected particles matter)
* During 2D classification w/out alignment Relion uses the angles and shifts, but the selected particles may be different
* By default, cryoSPARC ignores low-confidence particles in the output (same as `csparc2star.py --minphic 0.9`)
* Relion marginalizes over poses, cryoSPARC does not (by default)
* Relion makes full passes (by default), cryoSPARC uses minibatches
* Relion and cryoSPARC use different default parameters (normalization strategy, circular mask sizes, sampling points, maximum resolution, etc.)
* Both programs are non-reproducible (per-particle and volume outputs are not deterministic, even for the same random seed).

**3D**
* Same points as above with respect to `--minphic` and particle selection
* w/ global alignment, the input alignments are not used
* w/ local alignment, symmetry mismatch may be an issue (e.g. half the orientations could be missing), double-check the symmetry group
* In refinement, local searches are selected by setting the initial heal pix order to be equal to the order for local searches. In the GUI that is "global sampling N˚" and "local sampling N˚". Otherwise, previously determined angles and shifts are not used.
* In 3D, Relion marginalizes over poses, cryoSPARC does not
* Again, many parameter defaults differ, and may be impactful (initial resolution, as well as those mentioned above)
* Relion and cryoSPARC use different priors over the 2D shifts - try re-rextract the particles using the refined centers from cryoSPARC
* After re-extracting to recover particle shifts normally distributed around 0, the translational search radius and step size can/should be decreased
* Reconstruct your particles directly with the known angles to validate angles and shifts, and to generate maps with absolute scale
* Extra rounds of refinement after GSFSC convergence in cryoSPARC may improve the resolution or improve the Guinier plot. These can be done directly in cryoSPARC using "force extra final passes" in the advanced options.
* However, at the true GSFSC limit, you will not be able to gain resolution in any program
* cryoSPARC uses dynamic masking by default, while Relion uses either no mask, or a single, user-provided mask. Try starting Relion without a mask, and using a `--continue` command to add an (aligned) mask after a few iterations, or once local searches begin
