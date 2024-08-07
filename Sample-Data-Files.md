# Location of Sample Data Files: 

## Data Used to Generate These Files:

`/eos/experiment/fcc/ee/generation/DelphesEvents/winter2023_training/IDEA/` - for IDEA
`/eos/experiment/fcc/ee/generation/DelphesEvents/winter2023_training/IDEA_SiTracking/` - for CLD

## IDEA 365:

`/eos/experiment/fcc/ee/jet_flavour_tagging/winter2023/samples_v5/IDEA_365_training/` - sample files
`/afs/cern.ch/user/e/emarlin/public/IDEA_365_config.yaml` - config file

## CLD 240:

`/eos/experiment/fcc/ee/jet_flavour_tagging/winter2023/samples_v5/CLD_240_training/` - sample files

## Codes used to generate these files: 

`/afs/cern.ch/user/e/emarlin/public/stage_all.py`

### EM stage_all.py Documentation:

This code is very similar to stage_all.py already in fccanalysis. 

Note the inclusion of the "flavours" variable. Set the particle types you want to generate samples for. 

Removed deletion of stage1_files after stage2_files are created. Since only 7 stage1_files are generated I kept them so that in the event the stage2_files don't generate correctly you don't need to re-run the first stage. 

The big things you will want to edit are the --indir, --outdir, and outtmpdir. Where outtmpdir is where you will find the intermediate files and where the stage1_files will stay. 

Edit this line: `parser.add_argument("--sample", help="sample name", default="wzp6_ee_nunuH_HXX_ecm365")` to go from 365 for IDEA or CLD to 240.