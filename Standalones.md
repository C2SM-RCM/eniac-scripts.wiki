### Extract standalone (nsurf_diag, update_surface, vdiff_up, vdiff_down):
1) Clone icon-eniac
#$> git clone --recursive git@github.com:C2SM-RCM/icon-eniac
#$> cd icon-eniac
2) Clone eniac-scripts
#$> git clone git@github.com:C2SM-RCM/eniac-scripts
3) On kesch:
#$> eniac-scripts/standalone/nsurf_diag/extract_standalone.sh kesch gcc cpu /project/c14/data-eniac/standalones/nsurf_diag
4) Standalone is in standalone/nsurf_diag

### Run standalone validation test:
1) Clone icon-eniac
#$> git clone --recursive git@github.com:C2SM-RCM/icon-eniac
#$> cd icon-eniac
2) Clone eniac-scripts
#$> git clone git@github.com:C2SM-RCM/eniac-scripts
3) On daint:
#$> eniac-scripts/standalone/nsurf_diag/run_standalone_test.sh daint cray gpu /project/c14/data-eniac/standalones/nsurf_diag
4) Full validation results in experiments/atm_amip_test/

### Generate new serialization data:
1) Clone icon-eniac
#$> git clone --recursive git@github.com:C2SM-RCM/icon-eniac
#$> cd icon-eniac
2) Clone eniac-scripts
#$> git clone git@github.com:C2SM-RCM/eniac-scripts
3) On kesch:
#$> eniac-scripts/standalone/nsurf_diag/sh daint cray gpu /project/c14/data-eniac/standalones/nsurf_diag
4) generated serialization data for nproma=16, 2729, 20480 in experiments/atm_atmip_test