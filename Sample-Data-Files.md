# Location of Sample Data Files: 


## IDEA 365 Sample Files:

`/eos/experiment/fcc/ee/jet_flavour_tagging/winter2023/samples_v5/IDEA_365_training`

## Codes used to generate these files: 

`/afs/cern.ch/user/e/emarlin/public/stage_all.py`

### EM stage_all.py Documentation:

This code is very similar to stage_all.py already in fccanalysis. 

Note the inclusion of the "flavours" variable. Set the particle types you want to generate samples for. 

Removed deletion of stage1_files after stage2_files are created. Since only 7 stage1_files are generated I kept them so that in the event the stage2_files don't generate correctly you don't need to re-run the first stage. 

The big things you will want to edit are the --indir, --outdir, and outtmpdir. Where outtmpdir is where you will find the intermediate files and where the stage1_files will stay. 