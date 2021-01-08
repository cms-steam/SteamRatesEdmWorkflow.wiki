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
* `--full --offline --no-output` : ?? (do not change them).
* `--data` : use `--mc` if you're running on MC.
* `--process MYHLT`: gives the name "MYHLT" to some objects in the EDM root files you'll produce. Don't change this option, or it will cause bugs later.
* `--globaltag 103X_dataRun2_HLT_relval_v8`: sets the **global tag** you'll be using to run on data or MC. This is an **important option**, you need to be sure what is the correct global tag you need to use, otherwise you'll get errors. The [Frontier Conditions twiki](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideFrontierConditions) is a good resource for finding the correct global tags to use (they depend on whether you're running on data/MC, which specific data or MC sample you're running on, and which CMSSW release you're using) but it's not always up-to-date.
* `--max-events -1`: sets the maximum number of events over which your jobs producing EDM files will run. It is recommended to keep this option at `-1`, i.e. an unlimited number of events.
* `--prescale 2.0e34+ZB+HLTPhysics`: this is the name of the HLT prescale column for which you wish to estimate rates. If you're running on data, this prescale column should match the L1 prescale column used to record the data. The most important part of the prescale column name refers to the reference instantaneous luminosity to which it corresponds, in this case 2.0e34 /cm2/s. The L1 column name must reference the same luminosity. It's possible to estimate rates with a **tighter** (higher lumi) HLT column compared to the L1 (for that check section FIXME). If you're running over MC you can use the `--unprescale` option and avoid applying any HLT prescale.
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