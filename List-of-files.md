This page lists all of the different files found in the STEAM rates estimation tool, with a short explanation of their purpose. For most of them, more detailed comments are available inside the files.


# `Prod` directory

The `Prod` directory is where you can create and submit condor jobs which apply the HLT trigger you want to study to data or MC files.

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


## getMenu.sh

Shows an (obsolete) example of the `hltGetConfiguration` command.



# `Rates` directory