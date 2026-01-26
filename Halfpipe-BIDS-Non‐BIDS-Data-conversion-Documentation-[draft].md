# Halfpipe BIDS/Non-BIDS Data conversion Documentation
---

## 1. Overview

This documentation explains the workflow and logic behind **`init_workflow`**, `ResolvedSpec`, `Database`, `BidsDatabase`, and associated utilities in the Halfpipe pipeline. The main purpose of this pipeline is to take a **user-provided spec file** (defining files, features, settings, and models) and produce a **ready-to-run rawdata/ directory**, with **both BIDS-compliant and non-BIDS files resolved**, while maintaining metadata, `IntendedFor` relationships, and reproducibility.

---

## 2. Workflow Initialization

**Entry Point:** `init_workflow(workdir, spec=None, spec_path=None, bids_database_dir=None)`

### Stepwise Flow

1. **Load `Spec`**

   * If `spec` is `None`, loads from `spec_path` or `workdir/spec.json`.
   * Contains declarative information: files, settings, features, and models.
   * **No I/O is triggered when adding files via `Spec.put()`**.

2. **Initialize `Database(spec)`**

   * Automatically creates a `ResolvedSpec`.
   * **Resolves all spec files** into concrete `File` objects.
   * Handles three cases for each file:

     1. **Direct file** → path exists as-is.
     2. **Non-BIDS file patterns** → expanded via `tag_glob`.
     3. **BIDS datasets** → read using `BIDSLayout`, including sidecar metadata and `IntendedFor` inference.
   * Indexes files by tags, datatype, and associations.
   * **No filesystem I/O occurs** at this stage.

3. **Compute workflow**

   * Deterministic UUID based on:

     * Spec UUID
     * SHA1 of resolved files
     * Halfpipe version
   * Ensures **reproducible workflows** for identical inputs.

4. **Check for cached workflow**

   * `uncache_obj(workdir, ".workflow", uuid)`
   * Returns existing workflow if identical inputs already processed.

5. **Initialize `BidsDatabase(database)`**

   * Maps resolved files to **BIDS-compliant paths**.
   * Prepares metadata and sidecar templates.
   * **No I/O yet**.

6. **Collect BOLD files**

   * Uses `collect_bold_files(database, post_processing_factory, feature_factory)`.
   * Resolves functional images needed for preprocessing and feature extraction.

7. **Convert files to BIDS using `convert_all`**

   * Maps BOLD files and their associated fmap files to BIDS paths
   * Updates **`IntendedFor` metadata** in-memory
   * Performs these steps:

     * Assigns BIDS path for each BOLD file
     * For each associated fmap:

       * Assigns BIDS path
       * Skips non-fmap or magnitude images
       * Updates `IntendedFor` to include relative path of BOLD file
   * **All mapping and metadata updates occur in memory only** (no disk writes)

8. **Write rawdata folder**

   * `bids_database.write(workdir / "rawdata")`
   * Creates symlinks and JSON sidecars.
   * This is the first stage that triggers **actual I/O**.



---


**Flow chart**

```
init_workflow
(workflows/base.py::init_workflow)
│
├─ load_spec
│   (model/spec.py::load_spec)
│   ├─ read spec file (YAML / JSON)
│   ├─ validate spec structure
│   └─ return Spec
│
├─ Database(spec)
│   (ingest/database.py::Database.__init__)
│   │
│   ├─ resolve files via ResolvedSpec
│   │   (ingest/resolve.py::ResolvedSpec.__init__)
│   │   │
│   │   ├─ for each File in spec.files
│   │   │
│   │   ├─ direct file resolution, only append
│   │   │
│   │   ├─ non-BIDS resolution
│   │   │   (ingest/resolve.py::ResolvedSpec._resolve_fileobj_with_tags)
│   │   │   ├─ tag_glob(path)
│   │   │   ├─ expand glob to concrete file paths
│   │   │   ├─ extract entities from filenames
│   │   │   └─ create File objects
│   │   │
│   │   └─ BIDS resolution
│   │       (ingest/resolve.py::ResolvedSpec._resolve_bids)
│   │       ├─ initialize BIDSLayout
│   │       ├─ index BIDS dataset
│   │       ├─ convert BIDSFile → File
│   │       │   (ingest/resolve.py::to_fileobj)
│   │       ├─ load sidecar metadata
│   │       ├─ infer IntendedFor (fmap → func)
│   │       └─ attach intended_for rules to File objects
│   │
│   ├─ index resolved files
│   │   (ingest/database.py::Database.index)
│   │   ├─ tags_by_filepaths[path] = tagdict
│   │   ├─ filepaths_by_tags[tag][value].add(path)
│   │   └─ handle IntendedFor tag remapping
│   │
│   └─ Database ready for querying
│       (ingest/database.py::Database.get, associations, tagval, etc.)
│
├─ BidsDatabase(Database)
│   (ingest/bids.py::BidsDatabase.__init__)
│   ├─ initialize in-memory mappings
│   │   ├─ bids_paths     (file → bids path)
│   │   ├─ file_paths     (bids path → file)
│   │   ├─ bids_tags      (bids path → tags)
│   │   └─ _metadata      (bids path → JSON metadata)
│   └─ no filesystem writes yet
│
├─ collect_bold_files
│   (collect/bold.py::collect_bold_files)
│   ├─ query Database for BOLD files
│   │   (Database.get, Database.associations*)
│   ├─ find associated fmap files
│   │   ├─ IntendedFor rules
│   │   └─ entity-based fallback associations
│   └─ return:
│       └─ dict[bold_path → list[fmap_paths]]
│
├─ convert_all
│   (workflows/convert.py::convert_all)
│   │
│   ├─ for each BOLD file
│   │   │
│   │   ├─ BidsDatabase.put(bold_path)
│   │   │   (ingest/bids.py::BidsDatabase.put)
│   │   │   ├─ read tags from Database
│   │   │   ├─ normalize entities
│   │   │   │   (entity_longnames, format_like_bids)
│   │   │   ├─ build BIDS path
│   │   │   │   (bids.layout.writing.build_path)
│   │   │   ├─ collect metadata
│   │   │   │   (ingest/bids.py::get_bids_metadata)
│   │   │   └─ store mappings in memory
│   │   │
│   │   ├─ for each associated fmap
│   │   │   ├─ BidsDatabase.put(fmap_path)
│   │   │   ├─ skip non-fmap or magnitude images
│   │   │   │   (Database.tagval)
│   │   │   └─ ensure fmap has BIDS path
│   │   │
│   │   └─ update IntendedFor metadata
│   │       ├─ compute relative BOLD path
│   │       └─ update _metadata[fmap_bids_path]["IntendedFor"]
│   │
│   └─ all BIDS paths + metadata exist in memory
│
└─ BidsDatabase.write(workdir / "rawdata")
    (ingest/bids.py::BidsDatabase.write)
    │
    ├─ create rawdata/ directory
    │   (Path.mkdir)
    │
    ├─ write dataset_description.json
    │   (json.dump)
    │
    ├─ write image files
    │   ├─ mkdir subject/session dirs
    │   ├─ symlink original files
    │   └─ preserve valid existing links
    │
    ├─ write sidecar JSON files
    │   └─ includes updated IntendedFor
    │
    └─ remove stale files
        └─ enforce clean BIDS dataset
```

---


# 3. Core Classes & Detailed Responsibilities
---

## 3.1 Overview: Key Classes and Functions

| Component                              | Description                                                               | Notes / Key Methods                                                                                                            |
| -------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `init_workflow` (`workflows/base.py`)  | Orchestrates workflow initialization.                                     | Loads spec, builds databases, resolves BIDS mappings (via `convert_all`), materializes `rawdata/`, configures Nipype workflow. |
| `Database` (`ingest/database.py`)      | Indexes resolved files and entities.                                      | `get()`, `tagval()`, `put()`, `index()`, supports associations between files.                                                  |
| `ResolvedSpec` (`ingest/resolve.py`)   | Materialization layer: converts spec into concrete files.                 | Handles **three cases**: direct files, non-BIDS patterns, BIDS datasets (with sidecar + IntendedFor).                          |
| `BidsDatabase` (`ingest/bids.py`)      | Maps resolved files to BIDS paths, writes `rawdata/`.                     | `put()`, `to_bids()`, `write()`. Only stage that triggers actual filesystem writes.                                            |
| `convert_all` (`workflows/convert.py`) | Converts BOLD + fmap files to BIDS paths and updates IntendedFor metadata | Updates mappings in memory, used by `init_workflow` before `BidsDatabase.write()`                                              |

---


## 3.2. `Spec`: Declarative Data Specification

**Purpose:**
`Spec` is the **declarative, immutable specification of your dataset and analysis requirements**. It is primarily a **metadata container** with no I/O side effects.

**Key Features:**

* Holds:

  * `files`: list of `File` objects (each representing a dataset component)
  * `settings`, `features`, `models`: analyses definitions
  * `global_settings`: configuration parameters
* Generates a **UUID** based on contents + schema version → ensures reproducibility.
* Validation is done through `SpecSchema`, ensuring:

  * Unique names across features, settings, models
  * Unique `desc` for files where required
  * Models reference existing spreadsheets in `files`

**Key Methods:**

* `Spec.put(fileobj)`: Adds a `File` object to `files` **in memory only**.
  **Note:** This **does not touch the filesystem**; it simply extends the spec.

* `Spec.validate()`: Validates the spec against schema rules.

* `load_spec(path, workdir) / readspec(stdin_spec)`: Loads a spec from disk or stdin.

* `save_spec(spec, path, workdir)`: Saves a spec to disk, optionally backing up previous versions.

**Example:**

```python
from halfpipe.model.spec import Spec, File

spec = Spec(timestamp=datetime.now(), files=[])
fileobj = File(path="sub-01/anat/T1w.nii.gz", datatype="anat", tags={"sub": "01"})
spec.put(fileobj)  # no I/O, just adds to the spec in memory
spec.validate()
```

**Usage Context:**

* `Spec` to **declares what you have and want to process**.
* **It does NOT resolve files** or perform indexing.

---


## 3.3. `ResolvedSpec`: Materialization Layer

**Purpose:**
`ResolvedSpec` is the **first step in materializing the rawdata directory**. It takes a `Spec` and **resolves all file paths** to concrete `File` objects, handling **three distinct cases** of file inputs:

1. **Direct files** – paths that exist as-is on disk (standard files).
2. **Non-BIDS file patterns** – paths specified via globs or tags that must be expanded using `tag_glob`.
3. **BIDS datasets** – files inside a BIDS dataset, including sidecar metadata and `IntendedFor` relationships (e.g., fieldmaps → functional runs).

**Creation:**
`ResolvedSpec` is automatically created **when `Database` is initialized**:

```python
database = Database(spec)
# internally calls: resolved_spec = ResolvedSpec(spec)
```

**Key Responsibilities:**

1. Materialize abstract spec files into actual `File` objects

2. Handle **BIDS directories**:

   * Uses `bids.layout.BIDSLayout` to discover files
   * Loads sidecar metadata
   * Matches fieldmaps to target functional files using `IntendedFor`

3. Maintain in-memory mappings:

   * `fileobj_by_filepaths`: lookup `File` by resolved path
   * `specfileobj_by_filepaths`: lookup original spec file by resolved path
   * `fileobjs_by_specfilepaths`: multiple resolved files per spec file

**Core Methods:**

* `_resolve_fileobj_with_tags(fileobj)`: resolves non-BIDS file patterns / globs
* `_resolve_bids(fileobj)`: resolves files inside BIDS datasets, including `IntendedFor`
* `resolve(fileobj)`: dispatches to the appropriate resolver based on file type; returns list of resolved `File`s
* `fileobj(filepath) / specfileobj(filepath) / fromspecfileobj(specfileobj)`: lookup helpers

**Examples (inline, during resolution):**

```python
# When initializing the Database:
resolved_spec = ResolvedSpec(spec)

# Resolves direct files, non-BIDS patterns, or BIDS datasets
resolved_files = resolved_spec.resolve(spec.files[0])
for f in resolved_files:
    print(f.path, f.tags)
```

**Notes:**

* Supports **all three file types** (direct, non-BIDS patterns, BIDS)
* **Performs file discovery in memory only**; does **not copy or move files**
* Populates structures used later by `Database` and `BidsDatabase`


---

## 3.4 `Database`: Indexing and File Queries

**Purpose:**
`Database` **indexes resolved files for fast lookup by tags**. It builds a **queryable in-memory representation** of your dataset.

**Creation Flow:**

```python
database = Database(spec)  # internally creates ResolvedSpec if not provided
```

**What Actually Happens:**

1. `ResolvedSpec` is created (if needed)
2. For every resolved `File`:

   * Indexed by `tags` → `filepaths_by_tags` (tag → value → set of paths)
   * Indexed by path → tags → `tags_by_filepaths`
   * IntendedFor relationships applied

**Key Methods:**

* `put(fileobj)`: Add a new resolved file, updating indexes
* `index(fileobj)`: Internal method called during `put`/init
* `get(**filters)`: Query files by tags
* `associations(filepath, **filters)`: Return related files (e.g., fieldmaps for a functional scan)
* `tagval(filepath, entity) / tagvaldict(entity) / tagvalset(entity)`: Accessor methods
* `multitagvalset(entitylist, filepaths, prune)`: Combined tag queries
* `fillmetadata(key, filepaths)`: Populate metadata from files
* `metadata(filepath, key)`: Retrieve metadata

**Inline Example:**

```python
# Find all functional runs for subject 01
bold_files = database.get(sub="01", datatype="bold")

# Retrieve a specific tag
run_number = database.tagval(bold_files.pop(), "run")

# Find associated fieldmap
fieldmaps = database.associations(bold_files.pop(), datatype="fmap")
```

**Notes:**

* **Database does not move or write files**; it purely indexes them.
* `put()` triggers resolution if a new `File` is added.

---

## 3.5. `BidsDatabase`: BIDS Conversion Layer

**Purpose:**
`BidsDatabase` converts a `Database` into **BIDS-compliant dataset paths** and writes **symlinks + sidecars** to a `rawdata` folder.

**Creation Flow:**

```python
bids_database = BidsDatabase(database)
```

* Uses `database` to generate BIDS paths for each file (`bids_paths`, `file_paths`, `bids_tags`)
* Metadata is extracted from the database via `get_bids_metadata`
* Handles BIDS-specific requirements:

  * Numeric `run` values
  * `mask` / `roi` suffix adjustments
  * Long-form entity names (`task` → `acquisition` for fmap)
* Maintains **bidirectional mapping**:

  * `to_bids(file_path)` → BIDS path
  * `from_bids(bids_path)` → original path

**Key Methods:**

* `put(file_path)`: Assign or recalc BIDS path for a file
* `write(bidsdir)`: Write symlinks and sidecar JSONs to disk
* `tags(bids_path) / get_tag_value(bids_path, entity)`: Accessor methods

**Inline Example:**

```python
# Assign BIDS path for a file
bids_path = bids_database.put("sub-01/anat/T1w.nii.gz")

# Write all files to rawdata folder
bids_database.write("workdir/rawdata")

# Check BIDS-compliant tags
print(bids_database.get_tag_value(bids_path, "subject"))
```

**Additional context:**

* Works **closely with `convert_all`** during workflow initialization.
* `convert_all` updates:

  * BOLD file BIDS paths
  * Skips fmap files that are non-fmap datatype or magnitude images
  * Updates IntendedFor metadata for fmap → BOLD association
* `BidsDatabase.write()` **materializes the dataset on disk** after `convert_all` finishes in-memory updates.




*Example integration with convert_all:*

```python
bold_paths_dict = collect_bold_files(database, post_processing_factory, feature_factory)
convert_all(database, bids_database, bold_paths_dict)  # in-memory mapping
bids_database.write("workdir/rawdata")  # writes symlinks + JSON
```

**Notes:**

* `BidsDatabase.write()` is **the only step that writes to disk** (creates symlinks + JSON).
* All other BIDS computations are **in-memory only** until `write()`.



