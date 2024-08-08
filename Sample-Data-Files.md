# Location of Sample Data Files: 

## Data Used to Generate These Files:

`/eos/experiment/fcc/ee/generation/DelphesEvents/winter2023_training/IDEA/` - for IDEA
`/eos/experiment/fcc/ee/generation/DelphesEvents/winter2023_training/IDEA_SiTracking/` - for CLD

## Relavent Commands:

To run sample generation:

`python file/dir/stage_all.py` 
Use --opt 1 or 2 to run stage 1 or 2 specifically otherwise for each class it will run stage 1 then 2 and then repeat for the next class.

Training command:

`torchrun --standalone --nnodes=1 --nproc_per_node=4 -m weaver.train --data-train /eos/experiment/fcc/ee/jet_flavour_tagging/winter2023/samples_v5/stage2_H* --data-config /home/mgarciam/emarlin/weaver-core/weaver/nn/IDEA_365_config.yaml --model-prefix /afs/cern.ch/user/e/emarlin/private/weaver-core/weights --num-workers 0 --gpus 0,1,2,3 --batch-size 2048 --start-lr 1e-3 --num-epochs 40 --optimizer ranger --fetch-step 0.01 --log-wandb --wandb-displayname ND_PT_2048_ip0p2`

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