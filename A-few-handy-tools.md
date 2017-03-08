## Summarize counts by class from manual annotations

Once a set of manual annotation files exist, they are summarized (in one mat-file) according to the number of targets identified in each class for each time point. 

Start function where user must specify data access locations as input:

/ifcb-analysis/analyze_by_class/countcells_manual_user_training.m

The function **countcells_manual_user_training** takes two inputs: 

1. string specifying location of manual annotation files

1. string specifying location of raw data (*.hdr files)

Default output is stored in 'count_manual_DDDDDDDDD.mat' in the subdirectory called 'summary' in the same location as the manual result files, and where 'DDDDDDDDD' is replaced a string specifying the date on which the file is saved.

See example call by typing help on the MATLAB command line:

 &gt;&gt; **help countcells_manual_user_training**