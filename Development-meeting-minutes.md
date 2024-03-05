## 05.03.2024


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
