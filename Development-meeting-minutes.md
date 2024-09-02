## 02.09.2024

- Tomáš has implemented support for loading in a non-BIDS spec-file
- **AP Tomáš and Lea**: Have a look at unit test for new UI
- Violeta has finished a container build with fMRIPrep version 24, but there are many import errors
- **AP Violeta**: Make draft pull request for upgrading fMRIPrep
- **AP Ilya**: Review aCompCor usage recommendations in the literature to make sure that we have implemented it correctly
- We discussed how to improve the BrokenProcessPool situation.
  * Add a better error message
  * See if we can diagnose which exact step causes this error most often (ICA-AROMA?) and if we can replace that with a more efficient command

## 21.08.2024

Vi, Lea, Ilya & Nadza present. For README page, Nadza integrated Lea's feedback on group level user interface and output, and continued working on group-level command documentation. 

Priorities for the documentation currently are:
1. Finish main README page so nothing is missing or outdated

2. Add to README via wiki pages the following:
> 1. How to start container: including flags to use, how to download across different servers, use of HPCs, and how to control memory usage and processing power.
> 2. Expected format for inputs: examples of onset files, covariate files, json sidecars, what minimum information is needed depending on what imaging data is being processed.
> 3. What to expect from outputs: files that are output and their interpretation, how to open for inspection, how to quality control including what metrics to pay close(r) attention to.
> 4. How to deal with failed runs: re-running, adding subjects,features, models, or other workflow components, when to re-start entire processing vs when to add to existing processing.
> 5. How to troubleshoot (FAQ or list of common issues) as well as examples of other's work: scripts to ex. create onsets or run group-levels

## 14.08.2024

- AP Tomáš: Add a unit test to make sure UI modules can be loaded
- AP Tomáš: Add dependencies for new UI to `requirements.in`

## 09.08.2024

Vi and Lea met twice. Pre-commit issue and other dependency update problems were stemming from an update in ANTs that is now resolved, so PRs can be merged. BadZipFile error remains to be an ephemeral issue so more investigation is needed. A full build with *conda* that passes tests is now ready to be merged at [#704](https://github.com/HALFpipe/HALFpipe/pull/704). Vi and Lea discussed how to best approach the update and decided on generating multiple recipes of fmriprep (and its dependencies), starting by the latest one available). 

- AP Lea: Decide whether it is necessary to proceed with erasing `install-requirements.sh`, `requirements.txt`  and refactoring the `Dockerfile` before we can start the update. 
- AP Vi: Start new branch when `conda_nii` is merged and start updating requirements.
- AP Vi: Finalise names in `test_consistency` branch and merge.

## 23.07.2024

Ilya, Lea and Vi meeting only. Discussed next steps for fmriprep update: first we need to be able to build completely with conda in the current versions of our dependencies, then start upgrade by changing version numbers in recipes and seeing what breaks. Runtime dependencies for the packages built with conda recipes need to be explicitly mentioned. Discussed how to establish the statistical test for the distributions without ICA: KS test, KL divergence, the rule of thumb with effect size jump, and the approach Lea and Ilya followed in "Evaluating the replicability, specificity, and generalizability of connectome fingerprints" are options. After update is done, we need to choose on one of the already existing methods or devise our own and motivate it.

  * **AP Vi**: Fix pre-commit PR [#718](https://github.com/HALFpipe/HALFpipe/pull/718). Both pre-commit.ci and build is failing.
  * **AP Vi**: Leave implementation of statistical consistency check for later, and focus on getting a complete conda build with current fmriprep for the next weeks. 
  * **AP Lea**: Review Vi's PR [#708](https://github.com/HALFpipe/HALFpipe/pull/708) (prioritary) and old [#677](https://github.com/HALFpipe/HALFpipe/pull/677). Merge into main once review is passed to facilitate Vi's workflow. 
  * **AP Lea**: In a few weeks, have a look at the data and the KS results we already got in [SignificantDigits](https://github.com/HALFpipe/connectome_variability/blob/main/SignificantDigits.ipynb).






## 16.07.2024

Ilya, Lea and Nadza meeting only. Nadza wrote a draft for the group level user interface, output, and command section of the README page. Went through Lea's feedback on draft and discussed priorities for the documentation.

  * **AP Nadza**: Work in Wiki rather than branches. Add sections on: running/rerunning/adding models and workflow components after initial runs, FAQ, example covariates file, rs-fMRI UI tree, mcar/heterogeneity output. Finally, create for next meeting a list of priorities and key goals/wishes from a user perspective.

Weeks that Nadza will work on documentation: 8th July, 5th Aug, 9th Sept, 7th Oct, 4th Nov, 2nd Dec. Nadza will join HP development meetings on 16 July, 20 Aug, 17 Sept, 15 Oct, 12 Nov, and 10 Dec. Nadza may contact/meet with Lea during the above weeks as well to check any outstanding issues.

## 09.07.2024

Ilya and Vi meeting only. Vi has finished collecting data for all four participants (yay). We discussed that going forward, when we update fmriprep, we will only test for consistency in the settings without ICA-AROMA enabled (i.e. in the settings with normal distributions). The tests for the settings with ICA-AROMA enabled will follow in the future probably in the shape of a paper. Vi started implementing a way to do the consistency check by splitting the data in two distributions with 70 and 30 of the iterations we already have and creating the code for an independent t-test between these distributions. Vi created a visualisation of the test results with all cells that were not significant being transparent, and the cells for which the test was significant with a gradient of the p-values. The test results already look a bit weird, even for the Gaussian distributions. This might be because an independent t-test is not the right statistical test for this as the distributions are not really independent, but a dependent (paired) t-test would also not be correct.

  * **AP Vi**: Look for the correct statistical test to run. We also discussed wether we can make the test based on a 0.2 jump in effect size.
  * **AP Vi**: Comment `SignificantDigits.ipynb` notebook properly to facilitate pick-up of the ICA-AROMA testing in the future.
  * **AP Ilya**: Check Bayesian version of t-test with the values of the distributions for one of the cells to see if they match.

Next week Vi is on holiday. Will be back in the week of 22 of July and from then we will go heads with the update of fmriprep.

## 28.05.2024

Hi team! I took some notes of last meeting, but mainly of my part so please complete this if there is anything missing.

- Tomas presented updates on the UI project. We discussed how right now we cannot use different initial volume removal or slice timing settings for different features because of a limitation in Halfpipe.

  * **AP Vi**: Search for a dataset that contains `SliceTiming` info for Tomas. 
  * **AP Everyone**: Prepare some logos that can be made into stickers for next session. Find a dataset that includes a robust group difference and a correlation with a behaviour.

- Vi presented consistency results including a new participant and got started with the 100 iterations for the two subjects. One iteration with two subjects takes 04:35h (on_harmony and sleepy_brain datasets), one iteration that includes the multiband dataset takes 6.35h (on_harmony and emory datasets). Currently experiencing some problems with the scheduler as it leaves my jobs in priority nodes but they don't get started (looks like the scheduled nodes might be idle).
  * **AP Vi**: Look into Snellius documentation, perhaps choose a different partition.
  * **AP Vi**: Start thinking and prototyping how to aggregate the results of the iteration. Lea proposed looking into this [option](https://github.com/verificarlo/significantdigits) for metrics.

## 21.05.2024

### Agenda

- Dummy scan removal maybe doesn't work https://github.com/HALFpipe/HALFpipe/discussions/723

- Vi did one run with all types of test settings using `MultiProc` plug-in in Snellius. This took 1:43h with one dataset. Decided to submit the same batch script 100 times to parallelize the tasks in the future, and also increase the number of datasets. In terms of which files to put in the zip, we decided to keep the tsnr image after fmriprep only, to avoid having one tsnr image per test setting.
  * **AP Vi**: Features are stored in `./pytest-0/pcc_mask1/Subject_13192_features.zip`. Do some fixes: (1) Change location of output directory and (2) include timestamp and dataset into zip name (such as `ds-00000_sub-1242_time-20240518`).
  * **AP Vi**: Take another participant from another dataset and run both in Snellius.
  * **AP Vi**: Refactor the code outside of the test framework and make it a command of Halfpipe. Meet with Lea to discuss technical details.

- Vi showed visualisations of results with no confounds. Ilya suggested adding confidence intervals.
  * **AP Vi**: Send jupyter notebook to Tomas so he can check whether he can adapt it to make new visualizations with a color range of the correlation pairs.
  * **AP Vi**: Include a confidence interval.

## 14.05.2024

- Vi submitted a [fmriprep issue](https://github.com/nipreps/fmriprep/issues/3286) on the bad registration with ADHD dataset. 
  * **AP Lea**: Send invitation to the fmriprep mattermost?

- Vi presented results obtained from all ICA and confound combinations, except for the option with no confounds. Vi, Ilya and Lea discussed additional checks that are possible (such as plotting the range of absolute differences) and discussed the meaningfulness of the range of variation in the correlations. 
  * **AP Vi**: Update presentation to add results of runs without any confound removal. 

- Vi & Lea met to refactor code snd make it more efficient last week. After some adaptations the new implementation now runs for `opts.nipype_run_plugin = "Simple"`, but setting it to `"MultiProc"` lead to `BrokenProcessPool` error in Vi's host computer. Additionally, looping through the results in the derivatives does not work with the `BIDSIndex` class.
  * **AP Vi**: Try running code for MultiProc setting in Snellius.  
  * **AP Vi**: Fix problems to look in the derivatives folder with `BIDSIndex` and set up logic to zip desired files for one participant.
  * **AP Vi&Lea**:  Meet up to think of most optimal architecture changes to run the ~100 times iteration of the test.

## 07.05.2024

- How to deal with group level workflow. We need to document it and, remove legacy code from HALFpipe

- Vi wrote a for loop to iterate through the different combinations. She ran into memory problems both in Node _smooth0 and Node melodic and fixed them by increasing the hardcoded timeout in pytest and allocating more memory to the batch script in Snellius. The way that the loop was written generated issues due to the impossibility of assigning different files to the same BIDS path. This lead to a series of warnings of the kind  [ `WARNING] to_fileobj: Skipping unsupported file "/tmp/pytest-of-root/pytest-0/test_extraction_dataset0_0/comb1/derivatives/halfpipe/sub-13192/ses-NOT3GEM001/func/task-rest/sub-13192_ses-NOT3GEM001_task-rest_feature-seedCorr_seed-pcc_stat-dof_statmap.nii.gz" because {'suffix': ['Unsupported value: statmap']} (resolve.py:85)` and to output that was not interpretable. This was fixed by re-implementing the way loop was written.
  * **AP Vi&Lea**: Meet tomorrow to check out code, improve the efficiency on how to repeatedly iterate combinations on the same subject, and set up a plan on how to run each of these combinations ~100 times.

- Vi is starting to face storage issues in her computer. We need to find a more sustainable way to store the current outputs from the test and also the future outputs.
  * **AP Lea**: Email the appropriate person in the US to ask for a spot in their server.
  * **AP Vi**: Research how complicated would be to apply for space in Snellius.


## 30.04.2024

- Charlotte Meinke has compared the reliability of [connectopic mapping](https://doi.org/10.1016/j.neuroimage.2017.06.075) between data that was processed with HALFpipe and data that was processed with the HCP pipeline. She finds an ICC for HALFpipe of 0.699, whereas the HCP pipelines have a much better ICC of 0.975. We have decided that this is not something we need to investigate.

- Nadza has encountered a crash related to `N4BiasFieldCorrection` that needs to be investigated
  * **AP Nadza**: Submit the crash and screenshots of the input image as an issue on the HALFpipe repository

- Lea has uploaded a branch that will allow users to completely disable ICA-AROMA by adding `"run_aroma": false"` to the `spec.json` file
  * **AP Vi**: Check the [error message](https://github.com/HALFpipe/HALFpipe/actions/runs/8797555264/job/24142693319?pr=719) that occurs when trying to build the container

- Vi found that running `fslreorient2std` does not fix the issue for the [ADHD-200 NeuroIMAGE](https://fcon_1000.projects.nitrc.org/indi/adhd200/) sample. We have decided to substitute it for [ds002422],m(https://openneuro.org/datasets/ds002422)
  * **AP Vi**: Submit an issue with the input image, the result image, and which steps were done to fMRIPrep
  * **AP Ilya**: Have a look at ADHD-200 NeuroIMAGE and maybe try running one subject in FSL

- Vi has run HALFpipe for the same participant locally and on the Snellius cluster
  * Some correlations changed by a magnitude of 0.8 or higher (calculated with a [Fisher z-transformation](https://en.wikipedia.org/wiki/Fisher_transformation)), which suggests that there is low consistency for some brain regions
    * **AP Vi**: Have a look at the time courses to determine why this is happening
  * **AP Vi**: Run the code a few times to see whether this difference is consistent

- Tomáš has implemented a way to load data that is not in BIDS format for the new user interface
  * Lea mentioned that the user interface only needs to ask for the metadata if it cannot be automatically discovered from the files. In that case, the user should be able to verify the value (or values) and modify them if they are incorrect.
  * Tomáš has separated the slice timing options into a new "Preprocessing" tab
  * Ilya mentioned that if images with different scan parameters are loaded at the same time, then it's important to make the user aware of that (display all values and the count). In the documentation, it also needs to be clear that overriding values manually may lead to problems when only part of the dataset should be overridden. 
 
![image](https://github.com/HALFpipe/HALFpipe/assets/789054/76f5ddaa-07fe-48d6-8e99-e2659badbb5f)

## 23.04.2024

- Nadza has run older version 1.2.2 on Snellius on ~40 subjects without ICA-AROMA, and with "aroma_melodic_dim": 0
  * This largely succeeded with only two out-of-memory failures, seems that older version of HP is less memory-intensive
  * **AP Nadza**: run newest developmental version on ~100 subjects without ICA-AROMA, to check whether problems are due to melodic
- Nadza identified the error in the files sent to Lea earlier in the week. It seems that when a condition does not exist for one subject (ex: in a TOL task there are no 4-step correct answers) the desc-contrast_matrix.tsv is empty, but no other warnings arise, so the rest of the processing proceeds without running the contrasts that use this regressor. 

- **AP Nadza**: Important to add to user manual: how different fieldmap meta-data must be specified in order to be read/processed correctly

- Vi presented progress on the consistency test. She added the Yeo demarcations to the functional connectivity matrix comparison computed with Schaeffer400. She implemented the calculation to compare the pattern of NaNs in the two correlation matrixes, which is summarized in the the percentage of shared locations where missing values occur. She implemented a way to calculate the halfpipe TSNR image on the fly as part of the consistency test. **AP Vi:** Look into adding the additional metric of spatial dependence that Lea suggested.

- Vi preprocessed three more subjects coming from the `adhd_200_neuroimage` dataset and the same subject that looked weird last week again. All of them had the problem that the EPI spatial normalization looked equally weird across them.
  * **AP Vi:** run preprocessing again after doing `fslreorient2std` on the functional file to discover if that fixes it.
  * **AP Vi:** Substitute the adhd participant in consistency test for one coming from a different dataset. (i.e. find a new 1.5T dataset, as we want the preprocessing to be the same for every participant and would not be as good to have ad hoc steps). **Suggestions for the dataset are welcome!**

- Vi wrote a toy model for Snellius and then used the batch script written in the call with Lea to run halfpipe on one subject with 5-6 sessions. This resulted in the famous BrokenProcessPool issue. **AP Vi:** Send participant data and batch script to Tomas so he can replicate the error when troubleshooting this error. Try preprocessing in Snellius again either with only one session of the same subject or with a different one.

- Tomáš has implemented a way to input data that is not in BIDS format for the new user interface. Data that is input fully will be indicated by a green border

## 16.04.2024

- Nadza has run a few subjects with `--keep all` and `--nipype-resource-monitor`, but these do not fix the issues
  * Ilya suggested it would be good to run without ICA-AROMA entirely, to rule out that this is causing the memory issues
  * Lea mentioned that due to the unusual setup of the cluster queues on Snellius, it may be a bigger project to ensure support for a complex multi-band dataset like ABCD
  * **AP Lea**: Implement flag to disable ICA-AROMA entirely
  * **AP Nadza**: Try different datasets (single- and multi-band) with both the current development version (with  and an older version to diagnose where the issue lies

- Nadza will be starting with re-structuring the documentation.
  * Priority will be to re-structure an update the README (fill in blanks and outdated sections) 
  * Another goal is to convert the quality control manual into the Markdown format
  * **AP Lea**: Go through support e-mails and compile a list of topics for FAQs

- Tomáš met with Lea about the multiprocessing setup and discussed requirements for the final implementation. See [slides](https://docs.google.com/presentation/d/1MEQdk-Wvln04ZF8WONA8Z4Ii7TzMpZNINHcWB_d0Qyo/edit?usp=sharing)
  * It's a bit tricky how to allocate workers while using system resources efficiently
  * Architecture can be either a main loop assigning tasks to workers, or workers taking tasks from a central queue
  * Which task is assigned next depends on available CPU cores, available memory and how many downstream connections does each node have
  * Use simple greedy heuristic instead of graph theoretical algorithms
  * **AP Tomáš**: Make a second toy model to see if the algorithm works, and then test it with real Nipype workflows

- Tomáš has made progress with the file input widgets for the user interface. These widgets are quite difficult to implement, since they are not available in Textual
  * Tomáš has implemented a `Context` object that produces the `spec.json` file
  * **AP Tomáš**: Finish file input interface and show us next week
  * Tomáš and Lea will meet next week to look at the code together

- Violeta is back and working on the consistency checks
  * Ilya suggested to use
    - The tSNR image of the minimally preprocessed image to assess the impact of changes in fMRIPrep, 
    - The tSNR image after all processing to assess changes in HALFpipe outputs
  * Also use ALFF and fALFF images
  * Currently the comparison between versions is implemented by visual comparison. Mean absolute difference and RMSE are calculated for images. Additional metrics might be
    - Spatial dependence (see [Wang et al. 2023](https://doi.org/10.1101/2023.04.18.537240))
    - Euclidean distance of difference
    - Pattern of missing values/NaNs should be in the same place
  * Tomáš suggested that there should be a binary output "pass or no pass"
  * **AP Vi**: Run processing for more versions
  * Lea will meet with Vi to figure out how to run and generate outputs for more versions

- From last week
  * **AP Lea**: Make issue for NeuroMark, which is an tool that provides an improved alternative to dual regression
  * **AP Lea**: Respond to Emily

## 09.04.2024

- Tomáš showed a new input widget for selecting files with typing completion
  * **AP Tomáš**: Use the `Tab` key for completion instead of of the `Shift+Right arrow` key combination
- Tomáš will continue working on the non-bids file input.
* **AP Tomáš**: Tomáš will meet with Lea to discuss the multiprocessing toymodel and further steps for the multiprocessing plugin 

- Lea will attend the Nipreps Hackathon in Boston from the 15th to 18th of May

- **AP Lea**: Make a GitHub issue for the addition of NeuroMark, assign to Vi. Get in contact with Cyrus.

- Miquel's question about pediatric data and Emily's suggestion about subject space outputs
  * Miquel should have a look and try out if it works. If not, we will support using a different template. This has consequences for comparing to adolescents/adults, but at least it would allow comparisons within the age group.
  * Emily's problem will be solved when we support lesion maps, because then the lesions will be masked out in template space.
  * This means we need to allow the selection of different templates and this should be a decision that the user can make. In this case, all atlases/seed masks/dual regression networks need to be in template space already
  * Ilya suggested it would be good to allow the selection of 3mm resolution for preprocessed image outputs
  * Implementation to be decided
  * **AP Lea**: Respond to both queries

## 02.04.2024

- Talk about the toy model for multiprocessing next week
  * **AP Lea**: Have a look
- Tomáš has uploaded some new code for the user interfac
  * **AP Lea**: Have a look
- We decided to move the consistency check from the continuous integration workflow to a new workflow

- The tSNR image in standard space is always calculated in the workflow (see https://github.com/HALFpipe/HALFpipe/blob/fc74cded917f594416545a614fd05b91c586b785/src/halfpipe/workflows/reports/func.py#L113-L115)
  * This is an easy way to calculate the tSNR image (**Vi**)
  * Ilya suggested that we should compare tSNR images in the consistency checks after minimal preprocessing by fMRIPrep and also after the full pipelines that we are running

- Quality control manual
  * Nadza mentioned that she is recommending that sites not look at the tSNR image for visual quality control
  * Ilya suggested that the tSNR image always be used in visual quality control, because it can help to spot outliers within datasets that might bias results. It is up to the rater to decide whether any single artifact might bias results, which can be a hard decision. For patient data, it might be a good decision to include as many as possible, whereas for population-based studies there is another criterion.
  * Maybe review recent pre-print on quality control procedures in AFNI at https://www.biorxiv.org/content/10.1101/2024.03.27.586976v1

- Nadza has trouble running HALFpipe on Snellius due to node allocation policy of the [`thin`](https://servicedesk.surf.nl/wiki/display/WIKI/Snellius+partitions+and+accounting) partition (16 cores/28 GiB of memory)
  * Lea suggested using the option `--mem-gb 1` to force Nipype to run higher memory usage nodes serially
  * Lea suggested using the option `--nipype-resource-monitor` for individual subjects to get an idea for how we need to adapt memory limits. Ilya suggested applying this to some other datasets that caused problems in the past
  * **AP Lea**: Edit Nadza's submission scripts
  * **AP Lea**: Send examples of SLURM scripts to Vi and Nadza

- **AP Nadza**: Run an open dataset on the server to create a reference dataset for group statistics with patient groups
  - Ilya suggested looking at the [Biswal et al. (2010)](www.pnas.org/cgi/doi/10.1073/pnas.0911855107) paper for a functional connectivity ground truth results
  - Lea mentioned the [Marek et al. (2022)](https://www.nature.com/articles/s41586-022-04492-9) paper that suggests sample sizes larger than 2.000 might be necessary to uncover robust brain-behavior associations on a brain-wide scale

## 19.03.2024

Next week there is no meeting. On the 2nd of April Tomas will be on vacation, so the week after that one (9/April) Tomas will aim to finalize the widget for auto-completion in the UI. When this is in a working state, Tomas will push this widget to his branch.

- Tomáš sent a multiprocessing toymodel to Lea. The toymodel re-queues failed tasks and starts a new process to try to process it again. In the end, the toymodel outputs two reports (dictionaries). One with the tasks' numbers, their start and finish times and the number of process that was taking care of it. The second reports (dictionary) shows the starts of the processes, their exit codes and exceptions. 
About the priority, there is a type of Queue called "PriorityQueue" which we can use when assigning the importance of the tasks. We thought about prioritising the tasks based on the node posistion in the hierarchy and degree of connections. 
  * **AP Lea**: Have a look at the toymodel.
- UI: Tomáš is building Textual widget for task completion. Should be done for the next meeting.

- Vi reported her progress on the `test_consistency` project. Both Datalad and Openneuro downloads are supported (we could eliminate Openneuro later if desired). She preprocessed and obtained the features for all of the desired participants and datasets, and submitted the halfpipe derivatives to OSF. She started to implement a function to compare and visualize some of the results. A complete run with the 4 subjects will take about 13-14 hours, and potentially we run the risk that during this time the self-hosted runner loses connection with the server ([see this for reference](https://github.com/HALFpipe/HALFpipe/actions/runs/8279608674)). Vi adapted the current `continuous_integration.yml` file to only run the test_consistency with Halfpipe releases for now. 
  * **AP Vi**: Have to calculate the TSNR image from the func preprocessed files, potentially using a fslmaths function or the existing TSNR node. The preprocessed functional files are unnecessary for the final zip because we will not be running comparisons between them. After creating the TSNR images, the plan would be do some cleanup (e.g. possibly we also just want one of the DualRegression z_stat maps) and then resubmit the new version of the zip file to OSF.
  * **AP Vi**: Investigate a potential solution for the loss in connection between server and the runner. It could be that this issue is ephemeral, but maybe there is a way to ensure that it won't lose connection when running the test. Another idea would be to run this test as a script separately instead of as a part of the test suite. **AP Lea**: Provide input if she already has a hunch on how to tackle this. 

- Vi flies back on the 12th of April, and will be back working on the 15th of April. After return, it would be a good idea to run a batch script on the Snellius cluster where we preprocess the same features on the same subject 100 times to establish the inherent range of variation that comes from the stochastic components of the pipeline. This can be used to inform our `test_consistency` visualizations. It would be useful to see how Lea has done her batch scripts on HPCs in the past to make progress in this issue faster. **AP Vi and Lea (and Nadza?)**: Look into this together upon Vi's return? Seeing this script would potentially also be useful for Nadza (she could decide if she wants to join?)

- **AP Nadza**: Trace back how much memory was needed to fix the memory issues in data sets that failed previously. This could give us an idea about how much we should increase the mem estimation by default for the computationally intensive operations, such as ICA AROMA and ANTS. Nadza could perhaps also rerun some of these data sets with the --watchdog option.



## 12.03.2024

- Tomáš gave an update on the status of the user interface for loading files with a pattern such as `/mnt/data/{subject}/t1w.nii`, where the `{subject}` is automatically inserted after highlighting the corresponding part of the path.
  * Tomas will add feedback to the interface that includes the count of matching files. This will assist users in judging whether the input they made matches the data.
  * Lea suggested that possible next inputs/suggestions should be shown below the text input line to assist the user when entering paths. This may then be used for tab completion.
  * Lea suggested that the previous way of inputting via `{subject}`, etc., should remain possible
  * Lea suggested that placeholder text for the instructions could be added, to get a better feel for how the new widget would look and feel in practice

- Tomáš showed off a proof of concept for a new runner plugin that does not use a `ProcessPoolExecutor` but instead spawns individual processes for each step.
  * Discussion point was whether we really need a new runner plugin, or whether goals could be accomplished by simpler means. The approach with the runner plugin allows a better error message to be printed that includes the command that crashed.  
  * Lea suggested to continue with the implementation of the new runner plugin, first inside HALFpipe and then later potentially contribute it back to Nipype.
  * **AP Tomáš**: Send Lea the proof of concept and discuss next steps with her.

- Errors could also be avoided  by increasing `mem_gb` for the steps that always require more memory. This would require measurements of memory usage for the known problematic nodes such as Melodic, FLIRT or ICA-AROMA. **AP next week**: Maybe Nadza already has some idea for which datasets to use for this, let's ask her.

- Violeta finished a proof of concept that downloads a dataset from OpenNeuro and runs HALFpipe on it via Pytest.
  * **AP Lea**: Figure out remaining issues for downloading datasets after feedback from Violeta

- Nadza got access to Snellius. She would like to see more examples of batch scripts if we start using it as well.

## 05.03.2024

- Updating to fmriprep is a possibility by changing the version number in the fmriprep recipe (and the version of the nipreps dependency). Creating a halfpipe recipe, removing unnecessary `requirement.txt files` and `install-requirements.sh`, and adapting `Dockerfile` to reflect these changes remains to be done. This has lower priority because before upgrading fmriprep, we need to have a minimum working test of the consistency. **AP Lea**: Review current conda_nii branch, then merge into main.
- **AP Tomáš**: **BrokenPoolExecutor Issue** : A toy model is in progress to explore optimal use of the multiprocessing library, with findings suggesting manual setup may enhance logging. Tomáš will refine this model to allow for failed task resubmission.
    **UI Widget for Non-Bids Data**: As of this week, Tomáš will begin to work on an UI widget to facilitate non-bids data input.
- **AP Vi**: Fix datalad downloading issue in container or transition to openneuropy.
- Discussed plan for consistency metrics: Minimum working of `test_compare_consistency` should include atlas FC (non voxel-based feature) comparison and ReHo comparison (voxel-based feature).
<img src="https://github.com/HALFpipe/HALFpipe/assets/82386207/89d996be-c3cc-48d3-af28-50d248f17caf" width="800" height="550">

## Plan for consistency test
1. Create a test that downloads 3 participants from 3 datasets and processes them. 
1. Compare result with the reference results, which are manually preprocessed files with **HALFpipe 1.2.2**. Generate a consistency metric. 
1. Add a GitHub Actions workflow that runs this on every push to `main` with a criterion for success

## 28.02.2024

- Tomas and Violeta have access to Snellius now.
- Migration to Conda to build completely without pip succesful
- **AP Lea**: Show current code for data entry in HALFpipe (tag_glob) to Tomas for integration in new UI.  
- **AP Everyone**: Start updating at the beginning of each weekly meeting of how it went with the weekly goals. Reference the rest of the team when replying to an issue in the Google groups.


## 21.02.2024

- **AP Ilya**: Get access to Snellius cluster for Tomas.
- Migration to Ruff successful, linting issues solved.
- No word from the Freesurfer team yet. **AP Ilya**: send reminder. 

## 14.02.2024

- Migrating to Ruff *linting* process is causing issues across the whole repository. Lea will look into fixing this in a branch with Tomas
- `Squashing` and `merging`. - We will now be able to squash every commit coming from one pull request.
- `N4BiasCorrection` from Ants remains failing for people. In reality we have this already fixed but awaiting a merge either from us or from sdcflows. Vi will ask Chris for what he is expecting for this to go through.
- Nadza - Nypipe folder is missing. Lea suggests that we find a reproducible subject. It could be that the datasets are not good or that something is going astray with the simlink following.
- **New feature** - Including an option to output 3 mms isotropic images. For people that don't want to run features to halfpipe.
    - Waiting on fmriprep update so we can separate the preprocessing from the feature extraction, allowing for really fast computation of features.
- **Manual** - Nadja looks into .rst
- <ins>Tomas</ins>
    - Add an option to manually change the json file.
    - Comment all code so it is possible to take a break and go back to the project later.
    - Sit with lea to talk with `brokenprocesspool Error`

## 07.02.2024

**notes vi**

-- Allocation of tasks

- Fixing error log, improving verbosity -- Thomas
- Fixing sdcflows -- Vi
- Looking into upgrading dependencies -- Lea

-- Goals for new major release

- Upgrading niprep family (fmriprep, sdcflow, niworkflows...) - has priority. 
- Choosing fmriprep version should be based on literature? Talk with author of paper: https://www.biorxiv.org/content/10.1101/2023.04.18.537240v3
- New UI

-- Greg siegle problem. Reho-GMS problem

- Update the comparison <ins>GMS 10000 vs no scaling,</ins> 100, 1000, 10 (instead of 1).
- New test for connectivity matrix to see if GMS is affecting other features.
- Scaling by default for everything.
- Some voxels have 0.2 difference, most 0.02. The ones with the most difference seem to be in tissue boundaries. This might be because of the interpolation being nearest neighbours, but why does the scaling matter?
