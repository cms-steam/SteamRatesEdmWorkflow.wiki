This code allows you to estimate trigger rates for HLT menus which haven't yet been deployed online. Rates for individual trigger paths, datasets and CMS POGs and PAGs are produced. The code also enables dataset-dataset and trigger-dataset overlap rates to be estimated. The code is designed for STEAM HLT rates studies, but it can also be useful for HLT path developers.

You can obtain the STEAM rates estimation code like this:

`git clone https://github.com/cms-steam/SteamRatesEdmWorkflow.git`

You can also update your area with `git pull` though be careful since this may erase some changes you've made.

The HLT rates estimation workflow can be separated into two major steps:
1. **Creating EDM root files with trigger information**
2. **Trigger rates estimation**

# Step 1: Creating EDM root files with trigger information

Before you start, you need to know:
* Which **CMSSW setup** you're going to use. Subscribing to the hn-cms-relAnnounce hypernews will keep you up-to-date on the latest CMSSW releases. You can also check the latest instructions in the [SWGuideGlobalHLT wiki](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideGlobalHLT). The instructions may or may not be up-to-date.
* Which **HLT menu** you're trying to test. You can get the latest HLT menu corresponding to your CMSSW release by going to the top of your release (directory CMSSW_X_X_X/src) and doing
`git cms-addpkg HLTrigger/Configuration`
and then opening the file HLTrigger/Configuration/python/HLT_GRun_cff.py. The menu will be called something like "/dev/CMSSW_11_1_0/GRun/V11".
* Whether you'll be using **data or MC**. HLTPhysics data runs with high numbers of events can be found in [this twiki](https://twiki.cern.ch/twiki/bin/viewauth/CMS/TriggerStudiesChangesInDataTaking2018#High_rate_ephemeral_datasets_for). An important consideration when using data is whether the L1 menu used when the data was taken is the same as the one used by the HLT menu you're testing. If not you might consider using a ZeroBias dataset and re-emulating the L1 trigger.

`cd` to the "SteamRatesEdmWorkflow/Prod/" directory to start Step 1.

## The hltGetConfiguration command

The hltGetConfiguration command allows you to obtain all the information necessary to run your HLT menu and estimate the rates. This command takes a lot of option and is the source of most errors when trying to run the code. So be careful and make sure you're using all of the correct options. If you're not sure what is going wrong, cross-checking the command with a trigger expert is recommended.

That said, the latest known to work command for running on data is:

`hltGetConfiguration /dev/CMSSW_11_1_0/GRun/V11 --full --offline --no-output --data --process MYHLT --globaltag 103X_dataRun2_HLT_relval_v8 --max-events -1 --prescale 2.0e34+ZB+HLTPhysics --customise HLTrigger/Configuration/customizeHLTforCMSSW.synchronizeHCALHLTofflineRun3on2018data > hlt.py`

This will take a few tens of seconds and create a file called "hlt.py". The command here takes one argument and uses many options. Let's go through them:
* The mandatory argument is the HLT menu you're testing. Here it's `/dev/CMSSW_11_1_0/GRun/V11`.
* `--full --offline --no-output` : Do not change these options. They allow you to generate a full configuration file and set your own globaltag. `--no-output` suppresses messages printed on screen.
* `--data` : use `--mc` if you're running on MC.
* `--process MYHLT`: gives the name "MYHLT" to some objects in the EDM root files you'll produce. Don't change this option, or it will cause bugs later.
* `--globaltag 103X_dataRun2_HLT_relval_v8`: sets the **global tag** you'll be using to run on data or MC. This is an **important option**, you need to be sure what is the correct global tag you need to use, otherwise you'll get errors. The [Frontier Conditions twiki](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideFrontierConditions) is a good resource for finding the correct global tags to use (they depend on whether you're running on data/MC, which specific data or MC sample you're running on, and which CMSSW release you're using) but it's not always up-to-date.
* `--max-events -1`: sets the maximum number of events over which your jobs producing EDM files will run. It is recommended to keep this option at `-1`, i.e. an unlimited number of events.
* `--prescale 2.0e34+ZB+HLTPhysics`: this is the name of the HLT prescale column for which you wish to estimate rates. If you're running on data, this prescale column should match the L1 prescale column used to record the data. The most important part of the prescale column name refers to the reference instantaneous luminosity to which it corresponds, in this case 2.0e34 /cm2/s. The L1 column name must reference the same luminosity. It's possible to estimate rates with a **tighter** (higher lumi) HLT column compared to the L1 (for that check [this section](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/Overview-of-the-workflow#uncommon-use-case-running-over-a-different-prescale-column)). If you're running over MC you can use the `--unprescale` option and avoid applying any HLT prescale.
* The last option `--customise HLTrigger/Configuration/customizeHLTforCMSSW.synchronizeHCALHLTofflineRun3on2018data` is there to enable estimations of Run3 HLT menus by running on 2018 data. It will no longer be necessary when Run3 HLTPhysics data is available.
* You can also re-emulate the L1 menu by adding the following options: ` --l1-emulator uGT --l1 L1Menu_name`. This is useful when running over ZeroBias data. Though be warned, this option was last used many years ago for the HLT rates estimation, there could be bugs. Expert advice recommended if you want to try it.

After that command, you need to do the following:

`edmConfigDump hlt.py > hlt_config.py`


## Input files

### Data input files

If you're running over data, remember that HLTPhysics data runs with high numbers of events can be found in [this twiki](https://twiki.cern.ch/twiki/bin/viewauth/CMS/TriggerStudiesChangesInDataTaking2018#High_rate_ephemeral_datasets_for). Command line DAS to find the files corresponding to a specific dataset & run:

`dasgoclient --query="file dataset=/EphemeralHLTPhysics1/Run2018D-v1/RAW run=323775"`

(no wildcards, repeat for HLTPhysics{1-8})

You need to enter manually the file names you obtain into "list_cff.py" (replace any file names which might already be there). If you plan to run on local files (files on /eos sometimes count as local!) then do not forget to preappend "file:" at the beginning of each file name:

`inputFileNames=[`

`'file:/eos/cms/store/path/to/file/1.root',`

`'file:/eos/cms/store/path/to/file/2.root',`

`...`

`]`

You also need to enter the data file names into "list_cff.py", starting with "/store":

`inputFileNames=[`

`'/store/path/to/file/1.root',`

`'/store/path/to/file/2.root',`

`...`

`]`

### MC input files

If you're running over MC, you don't need to find paths for individual files, you only need a list of the MC datasets you want to use (DAS might be helpful here). Open the file ../MCDatasets/map_MCdatasets_xs.py and fill it with the MC datasets and the corresponding cross-sections (in pb). At this stage the numbers don't need to be accurate but they will be useful for normalizing the rates at the end of Step 2. For example:

`datasetCrossSectionMap = {`

`'/RelValQCD_Pt_600_800_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v2/GEN-SIM-DIGI-RAW' : 1000,`

`'/RelValQCD_Pt_80_120_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW' :  40000,`

`'/RelValWE_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW':              30000,`

`'/RelValWM_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW':              30000,`

`'/RelValZEE_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW':             2000,`

`'/RelValZMM_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW':             2000,`

`'/RelValZTT_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW':             2000,`

`}`

**IMPORTANT: do open ../MCDatasets/map_MCdatasets_xs.py and NOT any local copy you may have in the Prod directory, this one will be overwritten.**

Cross-section values can usually be found in [XSDB](https://cms-gen-dev.cern.ch/xsdb) though sometimes more accurate numbers are available elsewhere.

If you want to do a test run, put one file name into `list_cff.py` (see the "Data input files" section for more information about `list_cff.py`).


## Grid proxy

If you're running on remote files, you need to make a grid proxy and copy it into your private directory:

`voms-proxy-init --voms cms --valid 168:00`

`cp x509up_u12345 /afs/cern.ch/user/<letter>/<username>/private/`


## Test run

You can do a test run on 100 events by editing `run_steamflow_cfg.py`, setting `nEvents=100` and then running

`cmsRun run_steamflow_cfg.py &> log.txt &`

This will run over the first 100 events of the first root file in `list_cff.py`. A log file `log.txt` and a root file `hlt.root` will be created. Set `nEvents=-1` after the test.


## Creating and submitting condor jobs

Create an output directory for your future root files:

`mkdir /path/to/output/dir`

Create condor jobs for data by running the `cmsCondorData.py` script, for MC by running the `cmsCondorMC.py`. There are 3 mandatory arguments and 3 options:
* The 1st argument is always `run_steamflow_cfg.py`.
* The 2nd argument is the path to the top of your CMSSW release.
* The 3rd argument is the path to the output directory for your root files.
* The `-n` option allows you to set the number of input root files processed per job. For data, the default `-n 1` is recommended because other values could potentially lead to normalization problems in Step 2.
* The `-q` option allows you to set the "flavour" of your job. Each flavour corresponds to a different maximum running time. The default is "workday" (= 8h), but "longlunch" (= 2h) is usually enough. You can check other job flavours in [this page](https://batchdocs.web.cern.ch/local/submit.html) (look for "flavour").
* You can use the `-p` option to attach your grid proxy to your jobs (specify the path to your proxy after `-p`). When running over data, this is only necessary if the files aren't available at CERN. When running over MC, using the proxy is always recommended. However it's still possible to run on MC without a proxy, but in this case the `../MCDatasets/map_MCdatasets_xs.py` file will be ignored and only the `hardCodedDataset` encoded in the first lines of `cmsCondorMC.py` will be used.

Example:

`./cmsCondorData.py run_steamflow_cfg.py /path/to/CMSSW_X_X_X/src/ /path/to/output/dir/ -n 1 -q longlunch -p /path/to/your/proxy`

A directory called "Jobs" will be created, with subdirectories corresponding to each of your jobs. The log, error and stdout files will be copied in those subdirectories. Two files called "sub_total.jobb" and "condor_cluster.sub" will also be created. You can submit your jobs in two equivalent ways:

`./sub_total.jobb`

or

`condor_submit condor_cluster.sub`


## Uncommon use case: running over a different prescale column

It is possible to run the HLT menu over a prescale column that's tighter than the L1 column used to record the data. Normally HLTPhysics data is recorded with the tightest prescale column available, but the option to switch to a tighter column was useful in 2017 when a brand new column was added mid-year for the highest luminosities.

To run over a tighter column you'll need to add the L1 package to the top of your CMSSW release:

`git cms-addpkg L1Trigger/L1TGlobal`

and copy the L1 prescales xml file into the following directory:

`L1Trigger/L1TGlobal/data/Luminosity/startup`

Then, in the `SteamRatesEdmWorkflow/Prod` directory, edit `run_steamflow_cfg.py`:

`switchL1PS=True       # apply L1 PS ratios to switch to tighter column`                                                                                                                                     
`columnL1PS=1           # choose the tighter column ( 0 <=> tightest )`

The `switchL1PS` boolean must be set to `True`, and columnL1PS needs to be set to the integer corresponding to the tighter column you want to use, as determined by your xml file. You will need to specify the name of the L1 menu in an option of the hltGetConfiguration command.



# Step 2: Trigger counts and normalization

The scripts used to estimate rates are located in the `SteamRatesEdmWorkflow/Rates` directory. In this step 2, you will run over the EDM files produced in step 1. Alternatively, one can process existing EDM files (e.g. L1Accept RAW dataset) in order to study the actual online decision. Those files need to be on EOS as running on the grid isn't supported in this step 2.

## Creating and submitting condor jobs

To set up all the jobs you wish to send on HTCondor, open one of the `config_makeCondorJobsData.py` and `config_makeCondorJobsMC.py` files, according to your use case. You'll need to change the options in the `OPTIONS TO BE FILLED OUT` part of the file.

### Input files

You need to specify the input root files you'll use for Step 2 (these can be files you or someone else produced in Step 1, or RAW files with trigger information). There is an automated way to produce a list of these input files, by specifying their directory:

`makeInputFilesList = True`

`#Directory where your input root files are located`

`inputFilesDir = "/path/to/your/dir"`

The boolean `makeInputFilesList` needs to be set to `True`. `/path/to/your/dir` needs to contain **all** your files and **only** your files. The automated script will look into all subdirectories up to 5 levels deep. e.g. the code will look into `/path/to/your/dir/subDir1`, `/path/to/your/dir/subDir2`, `/path/to/your/dir/subDir1/subSubDirA` etc.

You can bypass the automated file input script by setting `makeInputFilesList = False`. Then you need to edit `filesInputData.py` or `filesInputMC.py` to contain all the file names you want to use. This can be useful if you just want to run a quick test.


### File type (data only)

There are some small differences in the format of the input root files according to how they were produced. There are 3 file type options:
* `file_type = "custom"` if you're running over files produced in Step 1.
* `file_type = "L1Accept"` if you're running over L1Accept files and studying scouting triggers.
* `file_type = "RAW"` if you're running over data files with HLT information that were NOT produced in Step 1, and you're not particularly interested in scouting triggers. This is useful when you want to study an HLT menu that has already been deployed online. If the HLT menu was already used to record data then Step 1 is unnecessary, you can just take recorded data with HLT information.


### Top of your CMSSW release

Specify the path to the top of your CMSSW release:

`cmsswDir = "/bla/bla/CMSSW_X_X_X/src"`


### JSON file (data only)

Provide the json file with the LS range over which you wish to calculate the rates:

`json_file = "/path/to/json.txt"`

Check on OMS the lumi sections for your run in which "Physics" is green. Check also the lumi section range for which the prescale column you want to study was used (do not include lumi sections outside of this range).


### Dataset/group/stream maps

**IMPORTANT: If you're an HLT developer, the `maps = "nomaps"` option is for you.**  In general, if you want quick results and don't care about dataset/group/stream rates, use the "nomaps" option. If you want to make use of more advanced options, read on.

With the STEAM rates estimation tool you can estimate HLT rates not only for individual trigger paths, but also for datasets, POGs and PAGs, etc. The `maps` option decides whether you calculate only individual trigger rates, or if you also get the dataset/POG/PAG/etc. rates.

`maps = "nomaps"` to get only individual trigger rates.

`maps = "somemaps"` to get dataset/group/stream information (e.g. when calculating rates for STEAM). Note that for this option to work, you need a Menu_HLT.py file with trigger-dataset, trigger-stream, trigger-group and dataset-stream maps. More information about how to produce this Menu_HLT.py file in this dedicated wiki page (FIXME with link).

`maps = "allmaps"` was useful in order to study the benefits of merging some datasets, and its effects on reducing the overlap rates between the different datasets. The goal was to reduce inefficiency in CMS data collection (see also [this presentation](https://indico.cern.ch/event/707206/)). This option is still available in case a similar study becomes relevant again. If you want to use it, you need to add a map to the Menu_HLT.py file called `newDatasetMap` which explains how you're merging the datasets. You only need to write datasets which change. The example below shows what you should write if you're merging the `DoubleEG`, `SingleElectron` and `SinglePhoton` datasets together into a new dataset `EG`:

`newDatasetMap = {`

        'DoubleEG'       : 'EG',

        'SingleElectron' : 'EG',

        'SinglePhoton'   : 'EG',

        #'Tau'                : 'Tau'  #this line isn't necessary

        'oldDataset1'   : 'newDataset',

        'oldDataset2'   : 'newDataset',

        'oldDataset3'   : 'newDataset',

`}`

The `Tau` line isn't necessary because the `Tau` dataset doesn't change. 


### Files processed per job and job flavour

You can customize the number of root files processed per job, and the job flavour you want to use. The default parameters are 5 files per job, and the "workday" flavour. The "job flavour" sets the maximum amount of time your jobs are allowed to run, "workday" corresponds to 8 hours, other flavours are explained [here](https://batchdocs.web.cern.ch/local/submit.html) (search for "flavour").

If you're fine with the default parameters set the boolean `isUnusual` to `False`, and don't care about what the values of the parameters n and queue are. Otherwise set it to `True` and customize the parameters. Please note that the default parameters aren't necessarily those you see in the config file.

Here's how you would customize the parameters to have 1 file per job and use the "microcentury" (1h) flavour:

`#Do you wish to use any unusual (non-default) options for the job flavour, and the number of files processed per job?`
                                                                                    
`#If you do, set the following boolean to True`

`isUnusual = True`

`#If you do, please also specify the following parameters:`                                                                                                                         

`#number of files processed per job`                                                                                                                                              

`n = 1`

`#Batch queue where you wish to send the jobs`

`queue = "microcentury"`


### Final steps

When you're done modifying the config file, save it and run it :

`python config_makeCondorJobsData.py`

or

`python config_makeCondorJobsMC.py`

This will create a directory with all the jobs to be submitted, called "Jobs". In the directory "Jobs/sub_raw" you'll find submission files which contain instructions to run the rate code on each individual root file. Those submission files are then grouped into jobs according to how many files per job you chose. Each job has its own subdirectory, e.g. "Jobs/Job_0", where the log and error files will be copied at the end of the job. You can try running locally over one root file as a test first :

`./Jobs/sub_raw/sub_0.sh`

Use the following script to send all jobs:

`./sub_total.jobb`

The various jobs outputs will be located in the "Results" directory.


## Merging the job outputs and getting the rates

The HTCondor jobs got the counts, and the results are spread out in various files. We need to consolidate the results, and scale the rates to their proper normalization. For that, we edit the config_mergeOutputsData.py or the config_mergeOutputsMC.py file.

### Datasets and cross-sections (MC only)

Open the ../MCDatasets/map_MCdatasets_xs.py file and make sure the correct cross-sections are assigned to the datasets you're studying. Example:

`datasetCrossSectionMap = {`

`'/RelValQCD_Pt_600_800_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v2/GEN-SIM-DIGI-RAW' : 1000,`

`'/RelValQCD_Pt_80_120_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW' : 40000,`

`'/RelValWE_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW': 30000,`

`'/RelValWM_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW': 30000,`

`'/RelValZEE_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW': 2000,`

`'/RelValZMM_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW': 2000,`

`'/RelValZTT_13/CMSSW_10_4_0-103X_upgrade2018_realistic_v8-v1/GEN-SIM-DIGI-RAW': 2000,`

`}`

**IMPORTANT: do open ../MCDatasets/map_MCdatasets_xs.py and NOT any local copy you may have in the Rates directory, this one will be overwritten.**

### Input luminsoity (data only)

Determine the input luminosity of your data by running brilcalc on your JSON:

`brilcalc lumi -u 1e33/cm2s -b "STABLE BEAMS" -i /path/to/json.txt --normtag /cvmfs/cms-bril.cern.ch/cms-lumi-pog/Normtags/normtag_PHYSICS.json > my_lumi.txt`

The normtag for your JSON may not be available yet, in which case you can drop the `--normtag` option.

Divide the total recorded luminosity by the number of lumi sections in your JSON. This is your average input luminosity, which you should write into the config file (but pay attention to the units!):

`#Write the average instant lumi of the json you ran over`
                                                                                                                              
`#Units: 1e34 /cm^2/s`
                                                                                                                                                                    
`lumi_in = 1.624`


### Target luminosity

This is the reference luminosity for which you wish to obtain HLT rates. Usually it's set the luminosity quoted in the name your prescale column (e.g. 2.0e34) but it could also be a custom value (e.g. the average luminosity of a run available on OMS with which you wish to make a comparison).

Note: the HLT rates are scaled linearly from input to target lumi. This linear assumption isn't true for large scalings, so make sure the two numbers are as close as possible (e.g. by choosing HLTPhysics data recorded at high luminosity). Differences of up to ~20% are fine.

`#Write the TARGET lumi for which you wish to calculate rates`
                                                                                                                             
`#Units: 10e34 /cm^2/s`                                                                                                                                                                   

`lumi_target = 2.0`


### HLT prescale (data only)

This is the source of a lot of confusion so please read carefully.

HLTPhysics data is data recorded after passing the L1 but with no HLT applied. This is why we're able to apply our own HLT menu and estimate rates. However, as you can imagine, keeping all data passing the L1 is impossible because the rate would be too high. So a large prescale is used when recording HLTPhysics data (it was 1100 in 2018).

**This prescale is applied before we even start applying the HLT menu in Step 1. You can see it as an "extra" prescale.**

We want to find the prescale used to record the HLTPhysics data. This is NOT the prescale of individual HLT paths belonging to the menu you're studying, this is just one unique, global number, which you can find on OMS. Look at the "HLT Prescale Sets" in the prescaling page for your run, and search for "HLT_Physics_part" (ignore the similarly named trigger path without "part"). There should only be one nonzero prescale (in any case, you can check the value for the prescale column you are studying).

Enter the value in the config file:

`#Write the HLT prescale used in the json you ran over`
                                                                                                                                   
`hlt_ps = 1100`


### Dataset/group/stream maps

Specify the maps option. Make sure this option is consistent with the one you used before when sending the counting jobs on condor.

`#Maps option should be the same one you use to make the condor jobs`

`#maps = "nomaps"`

`maps = "somemaps"`

`#maps = "allmaps"`


### Figures

If you don't want any figure:

`makeFigures = False`

Set 

`makeFigures = True`

if you want to make figures showing
* Group rates. Individual rates for each group are given as well as pure rates (events belonging to more than 1 group are excluded) and shared rates (events belonging to N groups are "shared", i.e. weighted 1/N for each of the groups).
* Dataset-dataset overlap rates. Symmetric 2D plot with individual dataset rates in the diagonal and overlaps between datasets in the off-diagonal. Large numbers off-diagonal indicate a high number of duplicated events (waste).
* Trigger-dataset overlap rates. Shows the overlap between triggers and datasets, including non-pure overlap (overlap of a trigger with the **rest** of the dataset it belongs to, not including the trigger under consideration). For each trigger the non-pure overlap with the dataset it belongs to should be higher than overlaps with all other datasets. Otherwise the trigger was assigned the wrong dataset and needs to be moved.

`makeFigures` is automatically set to `False` if you use the "nomaps" option, as there are no figures to draw. 


### Output directory of the trigger counting jobs

If for some reason the files you wish to merge are not in the default location, set the `diffLoc` boolean to `True` and specify the location:

`diffLoc = True`

`#If yes, please specify the directory where the job outputs are located`
                                                                                                           
`files_dir = "/path/to/output/dir/Raw"`

Otherwise set it to False and don't care about what's specified in the files_dir variable:

`diffLoc = False`

`#If yes, please specify the directory where the job outputs are located `                                                                                                          
`
files_dir = "whatever"`


### Final step

Save the config file, then run it:

`python config_mergeOutputsData.py`

or
 
`python config_mergeOutputsMC.py`

The merged .csv files will be in the "Results" directory, any figure drawn will be in the "Figures" directory. If you used the "somemaps" or "allmaps" option, you'll have several .csv files with physics path rates, scouting path rates, dataset rates, group rates, etc. If you used the "nomaps" you should only have two .csv file, "output.path.misc.csv" with all the path rates of your menu, and "output.global.csv" with some information about the data you ran over (number of lumi sections, number of events, scale factor applied to get the rates).


### Explanation of the different output csv files ("somemaps" or "allmaps" options)

**output.path.physics.csv** : rates for individual HLT paths belonging to
"physics" datasets. (i.e. datasets used for normal CMS analyses,
rather than for commissioning, or for more unusual analyses like those
making use of scouting or parking triggers).

**output.path.scouting.csv** : rates for scouting trigger paths. Scouting
data is special: only HLT information is saved, there's no event
reconstruction. This allows the event size to be reduced and higher
rates to be recorded. (However analyzers have to be careful that they
do have all the important information saved). Rates estimated here may be unreliable.

**output.path.parking.csv** : rates for "parking" trigger paths. Parking
is another way to avoid the usual constraints on HLT rates. Instead of
performing the event reconstruction immediately, the events are
"parked" and reconstructed later. This part doesn't work well yet, the rates always come out zero here.

**output.path.misc.csv** : rates for all other individual HLT paths. When
the code can't find the corresponding dataset in the Menu_HLT.py file,
this is where the HLT path ends up.

**output.dataset.physics.csv** : rates for "physics" datasets.

**output.dataset.misc.csv** : rates for all other datasets.

**output.stream.csv** : rates for streams, which are just groups of datasets.

**output.dataset_dataset_corr.csv** : overlap (correlation) rates between
datasets. It's a two-dimensional symmetrical table, with the rates of
individual datasets in the diagonal and overlaps in the off-diagonal.

**output.trigger_dataset_corr.csv** : table showing the overlap between
individual trigger paths and datasets. Used to check whether triggers
are assigned to the correct dataset.

**output.global.csv** : some information about the total amount of data
processed. Number of LS, events processed, and the scale factor from
counts to rates. Important for normalizing the rates.

**output.group.csv** : rates for the individual POGs and PAGs of CMS. For
any individual group (e.g. TAU) the pure count shows the rates for
triggers which are only used by this group.
The shared count is a weighted sum of trigger counts, with the weight
given by 1/N (N = number of groups sharing that trigger). e.g. for a
trigger path shared by TAU and EXO the weight is 1/2, for a trigger
belonging just to TAU the weight is 1/1.