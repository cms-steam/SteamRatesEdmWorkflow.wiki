This page lists all of the different files found in the STEAM rates estimation tool, with a short explanation of their purpose. For most of them, more detailed comments are available inside the files.


# `Prod` directory

The `Prod` directory is where you can create and submit condor jobs which apply the HLT trigger you want to study to data or MC files. This is where you do "Step 1" of the [rates estimation workflow](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/Overview-of-the-workflow).

## `run_steamflow_cfg.py`

Short script meant to be used in conjuction with the list of input files `list_cff.py` and the `hlt_config.py` file which you have to produce yourself (see the [overview of the workflow](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/Overview-of-the-workflow)). `run_steamflow_cfg.py` will run over all files in `list_cff.py`, keeping only the information over whether the HLT trigger was fired or not. Optionally, it can also switch the L1 prescale column used if you're running over data. You can edit the running options (maximum number of events, whether to switch the L1 column) at the beginning of the file. However, do not change the output file name, since that name is hardcoded elsewhere.


## `list_cff.py`

 List of input files for `run_steamflow_cfg.py`. For data, you need to edit it manually, for MC it can be created automatically from the datasets (recommended, unless you're doing a short test).


## `cmsCondorData.py`

Script to create condor jobs for running over data. It takes as mandatory arguments the name of the configuration file used to run your trigger jobs (recommended: `run_steamflow_cfg.py`), the top of your CMSSW release (`bla/CMSSW_X_X_X/src`) and the output directory (needs to already exist). Options: number of data files per job (recommended: 1, which is also the default), job flavour (determines how long the job will run), path to your grid proxy (only necessary if files aren't available at CERN):

`./cmsCondorData.py run_steamflow_cfg.py bla/CMSSW_X_X_X/src <remoteDir> -p <proxyPath> -n <nPerJob> -q <jobFlavour>`

The reason the option `-n 1` is recommended is because of potential issues in Step 2 of the rates calculation, when the JSON is used to count the number of lumi sections (LS) processed. If n > 1, in a rare case it's possible that two data files belonging to different datasets (e.g. HLTPhysics1 and HLTPhysics2) but with the same LS range are grouped together, in which case the LS counter will mistakenly avoid counting the LS coming from the second dataset. The rates normalization would then be wrong.

The `cmsCondorData.py` script will create a certain number of jobs, according to the `-n` option used and the total number of files in `list_cff.py`. Each job has its own directory, with an automatically generated configuration file `run_cfg.py` and the condor job itself `sub_0.sh`. `run_cfg.py` is a hybrid of `run_steamflow_cfg.py` and `hlt_config.py` and takes only `n` input files (as specified by your option). The error messages, terminal output, and log from the condor job will appear in the job's dedicated directory.

The `cmsCondorData.py` script also creates the master file for all the condor jobs, `condor_cluster.sub`. `condor_cluster.sub` specifies which condor jobs to run, the proxy to use (if specified), the names of the output, log and error files and the job flavour. You can find information about condor syntax [here](https://batchdocs.web.cern.ch/local/submit.html).


## `cmsCondorMC.py`

Similar to `cmsCondorData.py`, except it creates jobs to run over MC rather than data. The main difference is that with MC the recommended procedure is to use the option to run over many datasets at once, and generate `list_cff.py` automatically. The job creation is thus a little more convoluted than for data, with directories created for each dataset, and procedures to make sure that output files are sent to the directory corresponding to the correct dataset. But otherwise the basic structure is the same.

The recommended way to run `cmsCondorMC.py` is with a proxy, which will automatically generate `list_cff.py`. It's also possible to run without a proxy, in which case you'll need to manually edit `list_cff.py` with input files available locally at CERN. You can also to edit the name of the hardcoded dataset at the beginning of `cmsCondorMC.py` (this isn't strictly necessary but allows you to keep track of what you're doing). This feature is still a little clunky and not recommended.


## `getMenu.sh`

Shows an (obsolete) example of the `hltGetConfiguration` command.



# `Rates` directory

In this directory you'll find the scripts necessary to get HLT rates from ROOT files containing information about which trigger paths fired in which events. This is "Step 2" of the [rates estimation workflow](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/Overview-of-the-workflow), and you can run on ROOT files you created yourself in "Step 1", on files produced by somebody else, or even on data ROOT files produced centrally if you want to study an old HLT menu that has already been deployed online.

## `triggerCountsFromTriggerResults.py`

This is the most important script in the directory, it counts the number of times each trigger path is fired, and if you use the "somemaps" or "allmaps" options, it also counts dataset/group/stream rates, as well as trigger-dataset and dataset overlap rates. It creates as outputs multiple csv tables and one root file (for the overlap plots). It runs over one ROOT file at a time:

`python triggerCountsFromTriggerResults.py -i <inputfile> -j <json/dataset> -s <finalstring> -f <filetype> -m <maps> -M <maxEvents>`

Note: some of the "options" are in fact mandatory (the code could be revised to turn them into arguments).

* `-i <inputfile>` (mandatory): Write here the one ROOT file over which you want to run. The ROOT file needs to have information about which trigger paths fired in each event.

* `-j <json/dataset>` (mandatory): If running over data: write here the text file with the LS range you need in json format. If running over MC: write here the name of the MC dataset.

* `-s <finalstring>` (mandatory): Write a string here to give a unique tag to the names of the many output files which will be produced. e.g. if you write "test" your outputs will be called `output.path.physics.test.csv`, `histos.test.root`, etc.

* `-f <filetype>` (optional): `<filetype>="custom"` is the default, use it if you're running over STEAM ROOT files produced in "Step 1" of the [rates estimation workflow](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/Overview-of-the-workflow). `<filetype>="L1Accept"` if you're running over L1Accept files and studying scouting triggers. `<filetype>="RAW"` if you're running over data files with HLT information that were NOT produced in Step 1, and you're not particularly interested in scouting triggers. This is useful when you want to study an HLT menu that has already been deployed online.

* `-m <maps>` (optional): "nomaps" (default option, use none of the maps found in `Menu_HLT.py`), "somemaps" (use the maps allowing estimation of the dataset/group/stream rates) or "allmaps" (use all maps used in "somemaps" and also maps describing dataset merging).

* `-M <maxEvents>` (optional): set a maximum number of events to be processed (useful for tests).

The general structure of the code is as follows: it begins by retrieving the options used and initializing many variables. Then there is a loop over events which counts how many times each trigger fires (some of the initialization is done in the first event of the loop). There are `if` statements checking if the maps from `Menu_HLT.py` are used, and if they're used extra counters are also incremented (counters for datasets/groups/streams and overlaps). Much care is taken to avoid double counting. At the end of the script, the output files (csv and root) are created and filled with the counts calculated previously in the event loop.

More detailed comments are available inside the code itself.


## `Menu_HLT.py`

This file contains the maps which are used in the advanced "maps" options of `triggerCountsFromTriggerResults.py`. You need to keep it updated as the HLT menu changes, see the instructions [here](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/Making-the-Menu_HLT.py-file-(STEAM-maps)).


## `condorScriptForRatesData.py`

This is the script that automatically generates condor jobs for trigger counts. The script first runs `make_ratesFilesInputData.py` to create a list of input root files to run over. Then it creates a "basic" job for each of those input files. Each "basic" job first executes `triggerCountsFromTriggerResults.py` to get the trigger counts and then `handleFileTransfer.py` to transfer the output files with the counts to an organized output folder. The "basic" jobs are grouped together into higher-level jobs, according to the number of files per job specified by the user. The higher-level jobs are the ones submitted to condor.

A master file for submitting the condor jobs is created (its structure is similar to that used in `Prod/cmsCondorData.py`, see also the [condor documentation](https://batchdocs.web.cern.ch/local/submit.html)). There's also a "sub_total.jobb" script created, which first removes any old job output which may exist and then submits the freshly created condor jobs.

`condorScriptForRatesData.py` takes many options, some of which are mandatory:

`python condorScriptForRates.py -j <json> -e <CMSSWrel> -i <infilesDir> -f <filetype> -n <nPerJob> -q <jobFlavour> -m <maps>`

* `-j <json>` (mandatory): full path to the luminosity json file

* `-e <CMSSWrel>` (mandatory): directory where the top of a CMSSW release is located (write /full/path/to/CMSSW_X_X_X/src)

* `-i <infilesDir>` (optional): directory where the input root files are located. By default, the code will take whatever is already in the existing `filesInputData.py` file. If you specify a new directory, a new file is created, but the old one is copied so you have an opportunity to recover it.

* `-f <filetype>` (optional): only a few strings are accepted: "custom" (default option) or "RAW" or "L1Accept". See the documentation for [triggercountsfromtriggerresultspy](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/List-of-files#triggercountsfromtriggerresultspy).

* `-n <nPerJob>` (optional): number of files processed per condor job (default=5).

* `-q <flavour>` (optional): job flavour, determines how long a condor job will run. Default is `workday`. Again, always check the [condor documentation](https://batchdocs.web.cern.ch/local/submit.html) when you have doubts.

* `-m <maps>` (optional): must be either "nomaps" (default), "somemaps" or "allmaps". Determines if the maps stored in `Menu_HLT.py` are used, see the documentation for [triggercountsfromtriggerresultspy](https://github.com/cms-steam/SteamRatesEdmWorkflow/wiki/List-of-files#triggercountsfromtriggerresultspy). 


## `condorScriptForRatesMC.py`

Very similar to `condorScriptForRatesData.py`, except this script generates condor jobs for MC rather than data. The main difference is that MC files are organised by dataset, and the script makes sure to organise the condor jobs by dataset too.


## `make_ratesFilesInputData.py`

Short script to automatically generate a list of input files from data (called `filesInputData.py`), starting from a user-provided directory. The script will look for files ending in ".root" up to 10 layers of subdirectories deep inside the input directory provided.

To run it: `python make_ratesFilesInputData.py -i /path/to/input/dir`.

Be careful, the script makes a few assumptions about the structure of the directory where it's located. I haven't seen it happen, but it could crash ungracefully if given a wrong directory.


## `make_ratesFilesInputMC.py`

Same as `make_ratesFilesInputData.py`, but for MC. Again, it's a little more complicated because of the organisation by dataset. 

To run it: `python make_ratesFilesInputData.py -i /path/to/input/dir`.

Give as an argument the last directory which contains as subdirectories the names of all MC datasets you want to consider.

The code first copies `../MCDatasets/map_MCdatasets_xs.py` to have a local updated version of the MC datasets to consider. Then it looks for root files into the input directory provided, going one level deeper (up to 10 levels) if none are found. When a root file is found, the code finds the name of the corresponding directory by looking at the last subdirectory considered. It then checks if this directory was present in `map_MCdatasets_xs.py`. If so, the code updates the file `filesInputMC.py` with the name of the directory as well as all the ROOT files corresponding to it.


## `handleFileTransfer.py`

Script that transfers output csv and root files from one trigger counting job to the correct output directories. This allows the output of a job to be well organized. The magic here happens with the `mergeNames` dictionary, imported from the `aux.py` file. The dictionary explains to which subdirectory each output file should go.

This script not meant to be used in a standalone way, better to let the jobs handle it. If you want to add a new kind of output file, you can always change the `mergeNames` dictionary in the `aux.py` file.