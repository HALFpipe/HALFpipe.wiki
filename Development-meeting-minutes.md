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

