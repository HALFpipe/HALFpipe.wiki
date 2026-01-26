## 1. Entry Point: Initial Workflow Setup

* **Function:** `init_workflow(workdir, spec, spec_path, bids_database_dir)` (`halfpipe/workflow/init.py`)
* **Purpose:** Initializes the workflow, loads spec, sets up the `Database` and `BidsDatabase`, and creates the mapping of BOLD → fmap files.
* **Relevant steps:**

  1. Loads or resolves the spec:

     ```python
     if not spec:
         spec = load_spec(workdir=workdir, path=spec_path)
     database = Database(spec, bids_database_dir=bids_database_dir)
     ```

     * `Database` initialization triggers **spec resolution** via `ResolvedSpec`.
  2. Collects BOLD files:

     ```python
     bold_file_paths_dict: dict[str, list[str]] = collect_bold_files(database, post_processing_factory, feature_factory)
     ```

     * Returns a mapping of BOLD file paths → associated fmap paths.
  3. Calls `convert_all()` to generate BIDS paths and populate `IntendedFor`.

---

## 2. Spec Resolution and File Indexing

### 2.1 Class: `ResolvedSpec` (`halfpipe/ingest/resolve.py`)

* **Purpose:** Turns a `Spec` or a BIDS dataset into a list of `File` objects, resolving file paths and metadata.
* **Key methods related to IntendedFor:**

1. **`_resolve_bids(fileobj: File) -> list[File]`**

   * Converts a `File` of `datatype='bids'` into resolved `File` objects using `BIDSLayout`.
   * **Steps:**

     * Loads BIDS layout:

       ```python
       layout = BIDSLayout(root=fileobj.path, ...)
       ```
     * Iterates over BIDS files in the layout:

       ```python
       for obj in layout.get_files().values():
           file = to_fileobj(obj, basemetadata)
       ```
     * Reads `IntendedFor` metadata from fmap sidecars:

       ```python
       metadata = SidecarMetadataLoader.load(file.path)
       intended_for_paths = metadata.get("intended_for")
       ```
     * Maps fmap → BOLD files, stored internally in:

       ```python
       intended_for: dict[str, list[frozenset[tuple[str, str]]]]
       ```

       * **Key:** target BOLD path
       * **Value:** list of fmap tags (frozsets)
     * Builds `informed_by` mapping of BOLD file tags → fmap tags.
     * Generates inferred rules for `file.intended_for` for fmap files:

       ```python
       intended_for_rules[f"{fmap_entity}.{fmap_val}"].append(f"{func_entity}.{func_val}")
       file.intended_for = intended_for_rules
       ```
     * This is where **automatic inference** happens if `IntendedFor` is missing or incomplete.

2. **`resolve(fileobj: File) -> list[File]`**

   * Decides whether a file should be resolved via `_resolve_fileobj_with_tags` (non-BIDS path) or `_resolve_bids` (BIDS path).
   * Updates internal mappings:

     * `fileobj_by_filepaths`
     * `fileobjs_by_specfilepaths`

### 2.2 Function: `to_fileobj(obj: BIDSFile, basemetadata: dict) -> File | None`

* Converts a `BIDSFile` to a `File` object with:

  * `datatype`
  * `suffix`
  * `extension`
  * `path`
  * `tags`
  * `metadata`
* Called during `_resolve_bids()` to generate resolved file objects.

---

## 3. Database Indexing

### 3.1 Class: `Database` (`halfpipe/ingest/database.py`)

* **Purpose:** Stores `File` objects and allows fast querying via tags.
* **Constructor:**

  ```python
  self.resolved_spec = ResolvedSpec(spec, bids_database_dir=bids_database_dir)
  for file_obj in self.resolved_spec.resolved_files:
      self.index(file_obj)
  ```

  * Indexes all files immediately after resolution.
* **Method: `index(fileobj: File)`**

  * Handles general tag indexing for files.
  * **Special Handling for fmap IntendedFor:**

    ```python
    if hasattr(fileobj, "intended_for") and fileobj.intended_for:
        for from_entity_val, to_list in fileobj.intended_for.items():
            ...
            add_tag_to_index(filepath, to_entity, to_tagval)
    ```

    * Ensures the **field map is associated with all BOLD files** referenced in `IntendedFor`.
    * Internal database mappings:

      * `tags_by_filepaths[filepath]` → dictionary of tags
      * `filepaths_by_tags[entity][tagval]` → set of file paths

---

## 4. BOLD → Field Map Association

### 4.1 Function: `collect_bold_files(database, post_processing_factory, feature_factory)` (`halfpipe/collect/bold.py`)

* **Purpose:** Returns a dictionary mapping BOLD file paths → list of associated fmap file paths.
* **Behavior:**

  * Reads from:

    * Database tags (`datatype='fmap'`)
    * `IntendedFor` metadata
  * Preserves multiple fmap associations for the same BOLD (AP/PA acquisitions).
* Output example:

  ```python
  {
      "/path/to/sub-01_task-rest_bold.nii.gz": [
          "/path/to/sub-01_dir-AP_epi.json",
          "/path/to/sub-01_dir-PA_epi.json"
      ]
  }
  ```

---

## 5. BIDS Conversion and `IntendedFor` Writing

### 5.1 Function: `convert_all(database: Database, bids_database: BidsDatabase, bold_paths_dict: dict)` (`halfpipe/workflow/convert.py`)

* **Purpose:** Converts BOLD and fmap files to BIDS paths and updates `IntendedFor` metadata in fmap files.

* **Steps:**

  1. For each BOLD file:

     ```python
     bold_bids_path = Path(bids_database.put(bold_path))
     ```
  2. Determine **relative path** for `IntendedFor`:

     ```python
     rel_bold_bids_path = str(Path(*parts_after_sub_dir))
     ```
  3. For each associated fmap:

     * Convert fmap to BIDS:

       ```python
       fmap_bids_path = bids_database.put(path)
       ```
     * Skip magnitude images:

       ```python
       if suffix in ["magnitude1", "magnitude2"]:
           continue
       ```
     * Update metadata:

       ```python
       if "IntendedFor" not in metadata:
           metadata["IntendedFor"] = []
       if rel_bold_bids_path not in metadata["IntendedFor"]:
           metadata["IntendedFor"].append(rel_bold_bids_path)
       ```

* **Outcome:** Each fmap file has a BIDS-compliant JSON sidecar containing `IntendedFor` pointing to its associated BOLD scans.

---

## 6. Summary of Function/Class Responsibilities

| Component                             | Responsible for               | Method/Function              | Notes                                     |
| ------------------------------------- | ----------------------------- | ---------------------------- | ----------------------------------------- |
| Spec resolution                       | Converts Spec → File objects  | `ResolvedSpec._resolve_bids` | Reads BIDS layout, collects `IntendedFor` |
| File object creation                  | Convert BIDSFile → File       | `to_fileobj`                 | Adds metadata, tags                       |
| File indexing                         | Populate database for queries | `Database.index`             | Handles `intended_for` for fmap files     |
| BOLD file collection                  | Determine fmap associations   | `collect_bold_files`         | Returns bold → fmap dictionary            |
| BIDS conversion & IntendedFor writing | Update JSON metadata          | `convert_all`                | Adds relative BOLD paths to `IntendedFor` |

---

✅ **Key Points**

1. **Explicit `IntendedFor`** from JSON sidecars is preserved.
2. **Implicit associations** are inferred using entity tags if JSON is missing.
3. **Field map magnitude images** are excluded.
4. **Multiple fmaps** for one BOLD are supported.
5. **Database indexing** ensures fast querying and proper fmap → BOLD mapping.

---
