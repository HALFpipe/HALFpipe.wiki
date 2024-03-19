## 19.03.2024
- Tomáš sent a multiprocessing toymodel to Lea. The toymodel re-queues failed tasks and starts a new process to try to process it again. In the end, the toymodel outputs two reports (dictionaries). One with the tasks' numbers, their start and finish times and the number of process that was taking care of it. The second reports (dictionary) shows the starts of the processes, their exit codes and exceptions. 
About the priority, there is a type of Queue called "PriorityQueue" which we can use when assigning the importance of the tasks.
  * **AP Lea**: Have a look at the toymodel.
- UI: Tomáš is building Textual widget for task completion. Should be done for the next meeting.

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
