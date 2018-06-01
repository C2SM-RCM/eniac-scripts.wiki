This short tutorial describes the main steps required to create (or update) a standalone from _ICON_ using the scripts provided in `eniac-scripts/standalones`.

For this tutorial, a standalone for the `nsurf_diag` routine in `atm_phy_echam/mo_surface_diag.f90` will be created. 

### Preparing the repositories

1) Clone the `icon-eniac.git` repository
```
#$> git clone --recursive git@github.com:C2SM-RCM/icon-eniac.git
```

2) Clone the `eniac-scripts.git` repository inside icon-eniac
```
#$> cd icon-eniac/
#$> git clone git@github.com:C2SM-RCM/eniac-scripts.git
```

### Creating the scripts

1) Change into `eniac-scripts/standalones`
```
#$> cd eniac-scripts/standalones/
```

2) Create a new directory under `standalones` and initialize it with the scripts from the template. The name of the subroutine used to create the standalone has to be used. A simple script is provided to generate the main scripts based on a template.
```
#$> ./common/init_new_standalone.sh nsurf_diag mo_surface_diag atm_phy_echam nsurf_diag
```

3) If the standalone does not require the dynamical code, disable existing _OpenACC_ statements.
```
#$> ln -rs common/noacc_list.txt nsurf_diag/
```

4) Create a list of external dependencies, one path per line, in a file named `external_dependencies.txt`
```
#$> echo "externals/mtime" >> nsurf_diag/external_dependencies.txt
```

### Extracting the standalone

1) Move back into the root of `icon-eniac.git`
```
#$> cd ../..
```

2) If you're creating a new standalone or you need to update intermediate patches, use the interactive mode. The following steps assume this is the case.
```
#$> export ENIAC_INTERACTIVE=1
```

3) Start the extraction script providing the machine you're running on (_Kesch_ or _Daint_).
```
#$> ./eniac-scripts/standalones/nsurf_diag/extract_standalone.sh kesch
```

4) _Step 1_: clones the _FTG_ tools and configures them to use a modified `icon_standalone` template.

5) _Step 2_: applies all the patches found in `nsurf_diag/patches/extract/init`

6) _Step 3_: configure and build icon and generate the capture code with _FTG_.

7) If _Step 2_ or _3_ was successful continue with next step. Otherwise, fix the compilation errors, generate the new patches and update the `eniac-scripts.git` repository.
```
#$> (fix errors)
#$> ./eniac-scripts/standalones/nsurf_diag/generate_patches.sh kesch extract init 
#$> (replace patches in eniac-scripts/standalones/nsurf_diag/patches/extract/init with new version from eniac_patches/extract/init)
#$> /eniac-scripts/standalones/nsurf_diag/extract_standalone.sh kesch # skip steps until Step 3
```

8) _Step 4_: applies all the patches found in `nsurf_diag/patches/extract/intermezzo`

9) _Step 5_: configure and build _ICON_ and generate the replay code with _FTG_.
 
10) If _Step 4_ or _5_ was successful continue with next step. Otherwise, fix the compilation errors, generate the new patches and update the `eniac-scripts.git` repository.
```
#$> (fix errors)
#$> ./eniac-scripts/standalones/nsurf_diag/generate_patches.sh kesch extract intermezzo 
#$> (replace patches in eniac-scripts/standalones/nsurf_diag/patches/extract/intermezzo with new version from eniac_patches/extract/intermezzo)
#$> /eniac-scripts/standalones/nsurf_diag/extract_standalone.sh kesch # skip steps until Step 5
```

11) _Step 6_: applies all the patches found in `nsurf_diag/patches/extract/finish` 

12) If _Step 6_ was successful continue with next step. Otherwise, fix the compilation errors, generate the new patches and update the `eniac-scripts.git` repository.
```
#$> (fix errors)
#$> ./eniac-scripts/standalones/nsurf_diag/generate_patches.sh kesch extract intermezzo 
#$> (replace patches in eniac-scripts/standalones/nsurf_diag/patches/extract/intermezzo with new version from eniac_patches/extract/intermezzo)
#$> /eniac-scripts/standalones/nsurf_diag/extract_standalone.sh kesch # skip steps until Step 5
```

13) _Step 7_: extracts a minimal standalone and copies required files into `standalone/nsurf_diag`.

14) _Step 8_: reset `icon-eniac.git` repository to starting state. Newly created `standalone/nsurf_diag` and if produced `eniac_patches` directories are left in repository.

15) _Step 9_: generate patches required to create reference data and run the standalone validation. The patches are stored in `standalone/nsurf_diag/eniac_patches`.

16) Replace the patches in `eniac-scripts/standalones/nsurf_diag/patches/run/` with the new versions in `standalone/nsurf_diag/eniac_patches`

17) Copy the FTG standalone executable in `standalone/nsurf_diag/src/tests/ftg_nsurf_diag_test.f90` to `eniac-scripts/standalones/nsurf_diag/src/tests`.

18) Generally the patches required for running the validation test and generating the serialization data are the same. All the patches in `eniac-scripts/standalones/nsurf_diag/patches/reference` will be applied.
```
#$> cd eniac-scripts/standalones/nsurf_diag
#$> ln -sr patches/run patches/reference
#$> cd ../../../
```

19) Commit the changes to the `eniac-scripts.git` repository and push to _GitHub_.

### Creating reference serialization data

0) SLURM submission credentials and partition can be overwritten by exporting `SBATCH_ACCOUNT and `SBATCH_PARTITION`
```
#$> export SBATCH_ACCOUNT=g110
#$> export SBATCH_PARTITION=debug
```

1) Run the `create_reference.sh` script to generate reference data for different values of nproma. The values used to generate the data is read from the `nproma_list.txt` file (default setup runs `nproma = 16, 2729, 20480`). The following command used _GCC_ as a compiler and runs the _CPU_ version on _Kesch_.
```
#$> ./eniac-scripts/standalones/nsurf_diag/create_reference.sh kesch gcc cpu
```

2) The new serialization data is stored in `experiments/atm_amip_test/ftg`. Current version of the serialization data is stored under `/project/c14/data-eniac/standalones/nsurf_diag`.

3) The directory `/project/c14/data-eniac/standalones/nsurf_diag/experiments/atm_amip_test` contains other files required to run the standalone (generally an empty directory).

### Running standalone validation test

0) SLURM submission credentials and partition can be overwritten by exporting `SBATCH_ACCOUNT and `SBATCH_PARTITION`
```
#$> export SBATCH_ACCOUNT=g110
#$> export SBATCH_PARTITION=debug
```

1) Run the `run_standalone_test.sh` script in order to perform a validation run of the standalone against known reference data.
```
#$> ./eniac-scripts/standalones/nsurf_diag/run_standalone_test.sh kesch gcc cpu /project/c14/data-eniac/standalones/nsurf_diag
```

2) The results from _Serialbox2_'s `compare.py` are summarized on standard output. The full validation output is stored in the `experiments/atm_amip_test/validation_nproma_###.result` files. The output data from the standalone is stored in `experiments/atm_amip_test/ftg` and the input data and output reference data are copied (_rsync_'d) to `${SCRATCH}/data/icon-eniac/sa_nsurf_diag/ftg/gcc/kesch/nproma_###`.
