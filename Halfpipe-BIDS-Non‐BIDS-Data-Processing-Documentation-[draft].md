# Halfpipe BIDS/Non-BIDS Data Processing Documentation

## Overview

This documentation explains the workflow and logic behind the `ResolvedSpec`, `Database`, `BidsDatabase`, and associated functions used in the Halfpipe pipeline for handling neuroimaging datasets. The key feature of this pipeline is its ability to handle **both BIDS-compliant and non-BIDS datasets**, and resolve relationships such as `IntendedFor` between functional and fieldmap images. It is basically how is the rawdata directory in the working directory created from the bids data file system or from non-BIDS file paterns.

**Main Responsibilities**

- Resolving input files from the spec (BIDS datasets or non-BIDS file patterns).
- Indexing files and entities (tags, datatypes, associations) for fast querying.
- Mapping resolved files to BIDS-compliant paths and assembling BIDS metadata.
- Materializing a clean BIDS rawdata/ dataset used as input to downstream workflows.
- Initializing a Nipype workflow for processing BOLD files and their associated field maps.

**Key classes and functions**

- **init_workflow**

    Orchestrates workflow initialization: loads the spec, builds the file databases, resolves BIDS mappings, generates the rawdata/ directory, and configures the Nipype workflow.

- **Database**

    Indexes resolved files by path and entity tags, manages metadata access, and provides query and association utilities used to match BOLD files with related fmap files.

- **ResolvedSpec**
    
    Ininiliazed from the 'Database' class, it resolves spec entries into concrete files by:
    - expanding non-BIDS glob patterns, or

    - indexing BIDS datasets via BIDSLayout, including metadata and IntendedFor inference.



- **BidsDatabase**

    Translates resolved files into BIDS-compliant paths, collects and updates sidecar metadata (including IntendedFor), and writes the finalized BIDS dataset to rawdata/.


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
## 1. First step
In `workflows/base.py` inside `init_workflow`:
```
if not spec:
    spec = load_spec(workdir=workdir, path=spec_path)

assert spec is not None, "A spec file could not be loaded"
logger.info("Initializing file database")
database = Database(spec, bids_database_dir=bids_database_dir)
```

- The Database is initialized using the loaded spec and an optional BIDS database directory.

- During Database initialization, a `ResolvedSpec` object is created internally to resolve all files in the spec.

ResolvedSpec resolves files as follows:
```
for fileobj in self.spec.files:
    self.resolve(fileobj)
```

Each fileobj from the spec is either:

- Non-BIDS: resolved via glob patterns, filename tags are extracted, and File objects are created (_resolve_fileobj_with_tags), or

- BIDS: resolved using a BIDSLayout, sidecar metadata is loaded, and IntendedFor rules are inferred (_resolve_bids).



After this loop, ResolvedSpec contains all resolved File objects, which are then indexed by Database for tags, associations, and metadata access.'

For more details check the following section **ResolvedSpec**.

# ResolvedSpec

`ResolvedSpec` is responsible for converting a high-level `Spec` into fully resolved `File` objects, which represent actual files on disk with parsed metadata, tags, and relationships. It bridges the gap between abstract dataset specifications (which may include placeholders, patterns, or BIDS directories) and concrete files that can be indexed and queried.


## Key Concepts

### What "Resolved" Means

---

## 3. ResolvedSpec: File Resolution and Tagging

`ResolvedSpec` is responsible for converting the input `Spec` into a list of `File` objects with consistent metadata and tag dictionaries.

### 3.1 Base Metadata

- Base metadata can be provided directly in the `Spec` file objects.
- `_resolve_bids` and `_resolve_fileobj_with_tags` merge base metadata with file-specific metadata.

### 3.2 BIDS Resolution Logic

- Loads all files using `BIDSLayout`.
- Converts `BIDSFile` objects to `File` objects via `to_fileobj`.
- Extracts `IntendedFor` metadata from fmap JSON sidecars.
- Maps functional files (`func`) to fieldmaps (`fmap`) using `frozenset` tag comparisons:
  - Builds `mappings` between entities: e.g., `(('task', 'musevent'), ('dir', 'PA'))`.
  - Generates `intended_for_rules` for each fmap: `{ 'dir.PA': ['task.musevent', 'run.01', 'run.02', 'task.videvent'] }`.

### 3.3 Non-BIDS Resolution Logic

- Uses template-based matching to locate files and extract tags from filenames.
- Resolves file paths and tags for later indexing.
- Ensures all resolved files are available for database indexing.

---

## 4. Database: Indexing and Tag Management

`Database` wraps a `ResolvedSpec` and provides fast lookup and filtering of files by tags.

### 4.1 Index Construction

- Each `File` is indexed by all its tags (`tags_by_filepaths`) and by entity-value pairs (`filepaths_by_tags`).
- Handles special relationships from `IntendedFor` for fmap files:
  - For each fmap entity, removes old tags and adds new tags for the intended functional files.

### 4.2 Core Functionalities

- `get(**filters)` → retrieve file paths matching specific tag-value pairs.
- `filter(filepaths, **filters)` → subset of files filtered by entity-value conditions.
- `associations(filepath, **filters)` → find files related to the input file based on shared entities and priorities.
- `associations2(optional_tags, mandatory_tags)` → advanced associations considering optional and mandatory tag constraints.
- `tagval(filepath, entity)` → get a single tag value.
- `tagvaldict(entity)` → retrieve the mapping of tag values to file paths.
- `tagvalset(entity, filepaths)` → get all observed tag values for an entity within optional file paths.
- `multitagvalset(entitylist, filepaths, prune=True, min_set_size=1)` → get all multi-entity tag combinations across files, optionally pruning sparse entities.



- **Resolution** is the process of turning abstract `Spec` file patterns into concrete files with fully populated tags and metadata.
- There are three main paths:

1. **BIDS**:
   - Traverse the BIDS directory using `BIDSLayout`.
   - Extract sidecar metadata (e.g., IntendedFor, phase-encoding directions).
   - Map fieldmaps to functional scans.
   - Generate fully tagged `File` objects that correspond to the BIDS dataset.

2. **Direct File Resolution:**

    - Condition: `len(get_entities_in_path(fileobj.path)) == 0 and fileobj.datatype != "bids"`
    - The file is considered a single concrete file on disk.
    - No expansion or globbing is performed.
    - The file is added directly to fileobj_by_filepaths.
    - Tags are taken directly from the spec; no further parsing is performed unless explicitly provided.
    - Outcome: The file is immediately resolved and indexed as a File object.

3. **Non-BIDS**:  
   - Expand `{tag}` placeholders in paths.
   - Create a `File` object for each match.


---

## Details

**Vocabulary:**

- **Spec**: An abstract description of files, often with placeholders (`{sub}`, `{run}`, etc.) or patterns.

- **ResolvedSpec**: Produces concrete `File` objects from a Spec, filling in:  
- **Actual file paths** – e.g., `sub-01/func/sub-01_task-rest_bold.nii.gz`  
- **Tags parsed from the paths** – e.g., `{'sub':'01','task':'rest','datatype':'func','suffix':'bold'}`  
- **File extensions** – e.g., `.nii.gz`  
- **BIDS metadata** (if applicable) – e.g., `{'RepetitionTime': 2.0}`  
- **Relationships** such as `IntendedFor` for fieldmaps – e.g., `fmap → func`  

**Key responsibilities of the resolving process:**

- Enumerate all files matching patterns in the spec.  
- Parse tags from file paths.  
- Handle BIDS directory layouts and metadata.  
- Track mappings:  
  - Resolved file → spec-level `File`  
    - `sub-01/func/sub-01_task-rest_bold.nii.gz` → `sub-{sub}_task-rest_bold.nii.gz`  
  - Spec-level `File` → all resolved files it produces  
    - `sub-{sub}_task-rest_bold.nii.gz` → `[sub-01, sub-02, ...]`  
  - Resolved file → resolved file object  
    - `sub-01/func/sub-01_task-rest_bold.nii.gz` → `File(path=..., tags=..., metadata=...)`
---

## Initialization

When a `ResolvedSpec` is created:

```
for fileobj in self.spec.files:
    self.resolve(fileobj)
```

Iterates over all File objects in the Spec.
Immediately resolves each file or file pattern into one or more concrete File objects.

Results of this are then stored in:

    fileobj_by_filepaths

    specfileobj_by_filepaths

    fileobjs_by_specfilepaths

At this point, all files in the spec are indexed and ready for querying.
File Resolution (resolve(fileobj))

Resolution depends on whether the file path contains entities (placeholders) and/or is a BIDS dataset. There are three main paths:
## 1. BIDS Directory Resolution


## 2. Initial Fork: BIDS vs Non-BIDS

When a dataset is passed into the system, the first step is determining whether it is **already BIDS-compliant** or **non-BIDS**.

### 2.1 Detection


The detection of whether data is BIDS-compliant or not occurs primarily in the **`ResolvedSpec` class**, specifically in the **`resolve()` method**.

**Workflow:**

1. **Method:** `ResolvedSpec.resolve(fileobj: File) -> list[File]`  
   **Input:** a `File` object, which may represent either a BIDS directory, a non-BIDS file, or a path template.

2. **Step 1: Check for BIDS entities in the path**  
   - Uses the helper function `get_entities_in_path(fileobj.path)`.
   - **Interpretation of the result:**
     - **Non-empty** → the path contains BIDS entities (like `sub`, `task`, `run`, `dir`) → the file appears to follow BIDS naming conventions (may be a single file or a template pattern).
     - **Empty** → no BIDS entities are detected in the path. In this case, the following situations are possible:
       1. The `fileobj` points to a **BIDS directory** (datatype might be `'bids'`) containing multiple files. The directory is scanned recursively using `BIDSLayout`.
       2. The `fileobj` is a **non-BIDS file or template path** that does not follow standard BIDS naming, but will be matched with `tag_glob` and `tag_parse` to resolve actual files and extract tags.

> **Note:** The empty result from `get_entities_in_path()` does **not automatically imply a non-BIDS dataset**, because it can also be a BIDS directory or a BIDS dataset that uses indirect path templates. This is why the `_resolve_bids()` vs `_resolve_fileobj_with_tags()` fork is critical: it interprets the context of the file beyond just entity detection.

3. **Step 2: Fork based on the check**
   - **BIDS directory (`datatype='bids'`)**  
     - Calls **`_resolve_bids(fileobj)`**:
       - Initializes a `BIDSLayout` to scan the directory.
       - Converts all `BIDSFile` objects to internal `File` objects (`to_fileobj`).
       - Reads `IntendedFor` from fmap sidecars and generates `mappings` between fieldmaps and functional scans.
       - Adds these mappings to `File.intended_for` for downstream indexing.

   - **Non-BIDS files**  
     - Calls **`_resolve_fileobj_with_tags(fileobj)`**:
       - Uses `tag_glob` and `tag_parse` to locate actual files.
       - Extracts tags from filenames or templates.
       - Constructs `File` objects with consistent `tags` and `metadata`.

4. **Step 3: Store resolved files**  
   - Both branches return a list of resolved `File` objects.
   - These files are stored in:
     - `self.fileobj_by_filepaths` → maps file paths to `File` objects.
     - `self.fileobjs_by_specfilepaths` → maps the original spec path to the list of resolved files.

**Summary:**  
The `resolve()` method is the **initial fork point** that determines how files are processed. The BIDS/non-BIDS distinction affects:
- Which internal method is called (`_resolve_bids` vs `_resolve_fileobj_with_tags`).
- How metadata and tags are extracted.
- How intended-for relationships are derived for fmap files.


### 2.2 Branch Logic

1. **BIDS directory (`datatype='bids'`)**
   - `_resolve_bids(fileobj)` is called.
   - Uses `pybids` (`BIDSLayout`) to enumerate files, extract metadata, and resolve `IntendedFor` mappings for fieldmaps.

2. **Non-BIDS files**
   - `_resolve_fileobj_with_tags(fileobj)` is called.
   - Uses `tag_glob` and `tag_parse` to match files based on regular expressions or template paths.
   - Generates `File` objects with associated tags from the filename or external metadata.

This **fork** is critical because subsequent processing assumes that all files have `tags` and `metadata`, but the method to generate these differs depending on whether the data is BIDS or non-BIDS.


Condition:

`len(get_entities_in_path(fileobj.path)) == 0 and fileobj.datatype == "bids"`

Steps:

    `_resolve_bids(fileobj) is called.`
- Checks if the directory exists and is readable; skips if not.  
  - **Function:** `_resolve_bids`  
  - **Code:** `if not exists(fileobj.path): ... return []`

- Initializes a BIDSLayout with optional caching in `bids_database_dir`.  
  - **Function:** `_resolve_bids`  
  - **Code:**  
    ```python
    layout = BIDSLayout(
        root=fileobj.path,
        reset_database=reset_database,
        database_path=self.bids_database_dir,
        validate=validate,
        indexer=BIDSLayoutIndexer(validate=validate, index_metadata=False),
    )
    ```

- Loads all files in the BIDS dataset.  
  - **Function:** `_resolve_bids`  
  - **Code:** `layout_files = list(layout.get_files().values())`

    - Converts each BIDS file into a `File` object.  
      - **Function:** `_resolve_bids`  
      - **Code:** `file = to_fileobj(obj, basemetadata)`

    - Merges any spec-level metadata.  
      - **Function:** `_resolve_bids`  
      - **Code:** `basemetadata.update(fileobj.metadata)`

    - Extracts tags from BIDS entities (`sub`, `ses`, `task`, etc.).  
      - **Function:** `_resolve_bids` (via `to_fileobj`)  
      - **Code:** `file.tags` is populated from entities in the path

- For fieldmaps (`fmap`):  

    - Reads `IntendedFor` from sidecar metadata.  
      - **Function:** `_resolve_bids`  
      - **Code:** `metadata = SidecarMetadataLoader.load(file.path)` → `intended_for_paths = metadata.get("intended_for")`

    - Maps fieldmaps to the functional scans they should correct.  
      - **Function:** `_resolve_bids`  
      - **Code:**  
        ```python
        for path in intended_for_paths:
            intended_for[path].append(fmap_tags)
        ```

- Updates `File` objects with `intended_for` relationships.  
  - **Function:** `_resolve_bids`  
  - **Code:**  
    ```python
    for file in resolved_files:
        if file.datatype == "fmap":
            file.intended_for = intended_for_rules
    ```

- Returns a list of all resolved files in the BIDS dataset.  
  - **Function:** `_resolve_bids`  
  - **Code:** `return resolved_files`

- **Outcome:** All files in the BIDS directory are fully represented with metadata and relationships, ready for indexing in `Database`.



## 2. Direct File Resolution (No Entities, Non-BIDS)

Condition:

`len(get_entities_in_path(fileobj.path)) == 0 and fileobj.datatype != "bids"`


Steps:

- The file is considered a single concrete file on disk.

- No expansion is needed; it is added directly to fileobj_by_filepaths.

- No additional tag parsing occurs unless specified in the spec.

- **Outcome:** The file is immediately resolved and indexed without pattern expansion.


### 3. Pattern Expansion (Files with Entities / Placeholders)

Condition:

```
len(get_entities_in_path(fileobj.path)) > 0
```

This condition is true when the spec-level path contains BIDS-style entities or placeholders
(e.g. `sub-{sub}, run-{run}, task-{task}`), meaning the path represents a pattern, not a single concrete file.

**Steps**

1) `_resolve_fileobj_with_tags(fileobj)` is called.

    **Function:** `ResolvedSpec._resolve_fileobj_with_tags`

    - Uses tag_glob(fileobj.path) to find all file paths matching the placeholders/patterns.

    **Function:** `tag_glob`

    **Result:** A list of (filepath, tagdict) pairs, where:

    - filepath is a concrete file on disk

    - tagdict contains entity values extracted from the path
    

For each matched path:

- Copies the spec-level File.

    **Function:** `file_schema.dump(fileobj)` → base dictionary

    **Purpose:** preserve datatype, metadata, and spec-level configuration

- Updates tags extracted from the path.

    **Function:** `_resolve_fileobj_with_tags`

    **Code:** `tagdict.update(filedict.get("tags", {}))`

- Sets file extension and template string (tmplstr) for traceability.

    **Extension:** extracted via split_ext(filepath)

    **Template string:** original spec path with regex removed

    `tmplstr = tag_parse.sub("{\\g<tag_name>}", fileobj.path)`

- Creates a fully resolved File object.

    **Function:** `file_schema.load(filedict)`



Adds resolved File objects to internal lookup tables:

`fileobj_by_filepaths[filepath] = resolved_fileobj`

- Enables lookup of resolved files by absolute path

`specfileobj_by_filepaths[resolved_fileobj.path] = fileobj`

- Links resolved file back to the spec-level definition

Stores all resolved files produced by this spec entry:

    `fileobjs_by_specfilepaths[fileobj.path] = resolved_files`

- Returns the list of resolved files.

Outcome

Each pattern-based spec entry expands into one or more concrete File objects.
All resolved files have:

- Real file paths

- Correctly parsed entity tags

- Proper extensions

- Traceability back to the original spec pattern

These resolved files are now ready to be indexed by Database.




Mapping After Resolution

For all three resolution paths, resolve updates internal mappings:

    fileobj_by_filepaths[filepath] → resolved File by its real path.

    specfileobj_by_filepaths[filepath] → original spec-level File.

    fileobjs_by_specfilepaths[spec_file.path] → all resolved files for a given spec File.

These mappings allow:

    Querying files by path or tags.

    Retrieving all files derived from a single spec-level file.

    Supporting associations for BIDS metadata (fieldmaps, intended_for, etc.).



`ResolvedSpec` is responsible for converting a high-level `Spec` into fully resolved `File` objects, which represent actual files on disk with parsed metadata and tags. It bridges the gap between abstract dataset specifications and concrete files that can be indexed and queried.

---

## Overview

- **Spec**: An abstract description of files, often with placeholders or patterns.
- **ResolvedSpec**: Produces concrete `File` objects from a `Spec`, filling in real paths, tags, extensions, and BIDS metadata if applicable.

Key responsibilities:

1. Enumerate all files matching patterns in the spec.
2. Parse file tags from paths.
3. Handle BIDS directory layouts and metadata.
4. Track mappings between spec-level `File` objects and fully resolved files.

---

Here 
```
        for fileobj in self.spec.files:
            self.resolve(fileobj)
```
it starts to resolve all file (or file patterns) inside the spec file, this happens still on init.

```
    def resolve(self, fileobj: File) -> list[File]:
        logger.debug(f'ResolvedSpec->resolve: {fileobj.path}')
        if len(get_entities_in_path(fileobj.path)) == 0:

            if fileobj.datatype == "bids":
                logger.debug(f'ResolvedSpec->resolve: len==0 ->bids')
                resolved_files = self._resolve_bids(fileobj)
            else:
                logger.debug(f'ResolvedSpec->resolve: len==0 -> else')
                resolved_files = [fileobj]
                self.fileobj_by_filepaths[fileobj.path] = fileobj
        else:
            logger.debug(f'ResolvedSpec->resolve: _resolve_fileobj_with_tags')

            resolved_files = self._resolve_fileobj_with_tags(fileobj)

        self.fileobjs_by_specfilepaths[fileobj.path] = resolved_files
```
here first it there is a if-else fork, checks if it is a bids path directly, then this happens.... If not then in can be directly added but this is if there are no entities such as.... If there are then _resolve_fileobj_with_tags. This is case for file patterns (non-bids)
Explain more detialy what happens in all of these 3 step types.

## Attributes

- `spec: Spec`  
  The original abstract `Spec` object.

- `bids_database_dir: Path | None`  
  Optional path for a BIDS database to cache metadata for efficient queries.

- `fileobj_by_filepaths: dict[str, File]`  
  Maps resolved file paths to fully resolved `File` objects.

- `specfileobj_by_filepaths: dict[str, File]`  
  Maps resolved file paths back to their source `Spec` `File` object.

- `fileobjs_by_specfilepaths: dict[str, list[File]]`  
  Maps a single spec `File` object path to the list of resolved files generated from it.

---

## Key Methods

### `resolve(fileobj: File) -> list[File]`

Determines whether a file needs **BIDS-specific resolution** or generic tag-based resolution:

1. Calls `get_entities_in_path(fileobj.path)` to check if path contains entity tags.
2. If no entities:
   - If `datatype=="bids"`, calls `_resolve_bids(fileobj)` to handle BIDS layout resolution.
   - Otherwise, treats it as a single file (`resolved_files = [fileobj]`).
3. If entities exist, calls `_resolve_fileobj_with_tags(fileobj)` to expand tag patterns.

Stores results in `fileobjs_by_specfilepaths[fileobj.path]`.

---

### `_resolve_fileobj_with_tags(fileobj: File) -> list[File]`

- Uses `tag_glob(fileobj.path)` to expand any `{tag}` or regex patterns in the path.
- Creates a `File` object for each matched path.
- Populates the `tags` dictionary for each resolved file.
- Links each resolved file to its original spec file in `specfileobj_by_filepaths`.

---

### `_resolve_bids(fileobj: File) -> list[File]`

Handles **BIDS dataset resolution**:

1. Validates existence of BIDS directory.
2. Initializes a `BIDSLayout` object to enumerate BIDS files.
3. Loads base metadata from spec-level `File` object.
4. Converts each BIDS file into a `File` object (`to_fileobj`).
5. Reads `IntendedFor` metadata for fieldmaps (`fmap`) to determine which functional scans they relate to.
6. Builds mappings (`informed_by`) between functional scans and fieldmaps.
7. Updates each `fmap` `File` object with `intended_for` rules.

**Key BIDS-specific behavior:**

- Supports multiple `fmap` intended-for targets.
- Preserves multiple phase-encoding directions (AP/PA) if present.
- Generates rules mapping `fmap` tags → functional scan tags.

---

### `put(fileobj: File) -> list[File]`

- Adds a new spec file to the resolved spec.
- Calls `resolve(fileobj)` to expand it into resolved files.
- Returns the list of resolved files.

---

### `resolved_files` (property)

- Yields all `File` objects currently resolved from the spec.
- Convenient for iterating over all known resolved files.

---

### `fileobj(filepath: str) -> File | None`

- Returns the resolved `File` object for a given filepath.
- If the filepath is unknown, returns `None`.

### `specfileobj(filepath: str) -> File | None`

- Returns the original spec `File` object from which a resolved file was derived.

### `fromspecfileobj(specfileobj: File) -> list[File] | None`

- Returns all resolved `File` objects generated from a specific spec `File`.

---

## Key Concepts

### What "Resolved" Means

- **Resolution** is the process of turning abstract `Spec` file patterns into concrete files with fully populated tags and metadata.
- Two main branches:

1. **Non-BIDS**:  
   - Expand `{tag}` placeholders in paths.
   - Create a `File` object for each match.

2. **BIDS**:
   - Traverse the BIDS directory using `BIDSLayout`.
   - Extract sidecar metadata (e.g., IntendedFor, phase-encoding directions).
   - Map fieldmaps to functional scans.
   - Generate fully tagged `File` objects that correspond to the BIDS dataset.

# ResolvedSpec: Process-Oriented Documentation

`ResolvedSpec` is the mechanism that converts abstract dataset specifications (`Spec`) into fully realized, queryable `File` objects. The resolution process ensures that every file has its path, tags, metadata, and relationships correctly populated.

---

## 1. Initialization

When `ResolvedSpec(spec, bids_database_dir)` is created:

1. Stores the original `Spec` object.
2. Optionally sets a path for a BIDS database (`bids_database_dir`) for caching metadata.
3. Initializes mappings:
   - `fileobj_by_filepaths`: resolved files keyed by their actual paths.
   - `specfileobj_by_filepaths`: maps resolved file paths back to their spec-level source.
   - `fileobjs_by_specfilepaths`: maps a single spec file path to all resolved files it generates.
4. Iterates over all `File` objects in the spec and calls `resolve(fileobj)` on each.

---

## 2. Resolution of Each File (`resolve(fileobj)`)

The resolution process depends on whether the path contains BIDS entities or patterns:

### Step 2a: Check for entity tags

- `get_entities_in_path(fileobj.path)` examines if the path contains `{tag}` placeholders.
- Branching:
  - **No entities**:
    - If `fileobj.datatype == "bids"` → call `_resolve_bids(fileobj)` (BIDS directory resolution).
    - Otherwise → treat as a single concrete file `[fileobj]`.
  - **Entities present** → call `_resolve_fileobj_with_tags(fileobj)` (pattern expansion).

---

### Step 2b: Non-BIDS / Pattern Expansion (`_resolve_fileobj_with_tags`)

Process:

1. Use `tag_glob(fileobj.path)` to expand all placeholders or regex patterns into actual file paths.
2. For each matched path:
   - Copy the spec-level `File` into a new `File`.
   - Update tags from the path (parsed via regex or tag parsing).
   - Assign extensions and template strings (`tmplstr`).
3. Store each resolved `File` in:
   - `fileobj_by_filepaths[filepath]`
   - `specfileobj_by_filepaths[filepath]`
4. Return the list of resolved files.

Outcome: every placeholder path is turned into one or more concrete `File` objects with tags.

---

### Step 2c: BIDS Resolution (`_resolve_bids`)

Process:

1. **Validate the BIDS directory**
   - Skip if path does not exist or cannot be read.
2. **Initialize BIDSLayout**
   - Uses the `bids_database_dir` for caching.
   - Indexes all files in the BIDS dataset.
3. **Load base metadata**
   - Copy any metadata already present in the spec-level `File`.
4. **Convert each BIDS file into a `File` object**
   - Calls `to_fileobj(obj, basemetadata)` for each file.
   - Updates mappings (`fileobj_by_filepaths`, `specfileobj_by_filepaths`).
5. **Read IntendedFor metadata for fieldmaps**
   - For files of type `fmap`, extract `IntendedFor` lists from sidecar JSONs.
   - Build `informed_by` mapping from functional files to their correcting fieldmaps.
6. **Generate entity mappings**
   - Compare tags between functional scans and fieldmaps to create relationships.
7. **Populate IntendedFor rules**
   - Each `fmap` file gets an `intended_for` attribute mapping it to functional scans it should be applied to.
8. Return the list of resolved `File` objects.

Outcome: the entire BIDS directory is parsed, metadata extracted, and relationships between files are fully represented.

---

## 3. Storing and Accessing Resolved Files

After resolution:

- `fileobjs_by_specfilepaths[fileobj.path]` → all resolved files from a spec `File`.
- `fileobj_by_filepaths[filepath]` → lookup a concrete `File` by its real path.
- `specfileobj_by_filepaths[filepath]` → trace back to the original spec-level file.

Property `resolved_files` yields all resolved `File` objects in the system.

---

## 4. Dynamic Updates

- `put(fileobj)` allows adding a new file to the spec.
- Calls `resolve(fileobj)` internally.
- Updates all mappings so that new files are immediately queryable.

---

## 5. Process Summary (Stepwise)

1. Start with abstract `Spec`.
2. For each spec file:
   1. Check if the path has tags/entities.
   2. If yes → expand into one or more files using `_resolve_fileobj_with_tags`.
   3. If no:
      - If BIDS → parse BIDS directory and metadata via `_resolve_bids`.
      - Otherwise → keep as-is.
3. Populate all mappings:
   - Resolved file → spec file
   - Spec file → list of resolved files
   - Resolved file → resolved file object
4. If BIDS:
   - Extract sidecar metadata.
   - Build `IntendedFor` relationships for fieldmaps.
   - Store all inferred mappings in each `File`.
5. Make files accessible via:
   - `fileobj(filepath)`
   - `specfileobj(filepath)`
   - `fromspecfileobj(specfileobj)`

---

## 6. Key Notes

- **Resolved** = concrete `File` objects with real paths, tags, metadata, and relationships.
- Handles both **pattern-based expansion** (non-BIDS) and **full BIDS datasets**.
- Ensures every file can be queried, associated, and indexed by a `Database`.
- Supports complex BIDS features like multiple fieldmaps and phase-encoding directions.



### IntendedFor Mapping

- `fmap` files can specify which functional scans they correct.
- `_resolve_bids` reads `IntendedFor` and converts it to rules stored in each `fmap` file.
- Supports multiple mappings and multiple phase-encoding directions.

---

## Example Usage


spec = Spec(...)  # abstract dataset specification
resolved = ResolvedSpec(spec, bids_database_dir=Path("/tmp/bids_db"))

for f in resolved.resolved_files:
    print(f.path, f.tags)

# Add new file dynamically
new_files = resolved.put(new_fileobj)

    Use Database to index resolved_files for queries, associations, and filtering.

Summary

ResolvedSpec ensures that:

    Every spec file is converted into one or more real File objects.

    All tags, metadata, and relationships (especially BIDS IntendedFor) are correctly populated.

    Downstream code (like Database) can work uniformly with both BIDS and non-BIDS datasets.




Then
```
    # init classes that use the database
    bids_database = BidsDatabase(database)
```
Here this activates the `BidsDatabase` class using the database instance. Then this happens on init:
```
class BidsDatabase:
    def __init__(self, database: Database) -> None:
        self.database = database

        # indexed by bids_path
        self.file_paths: dict[str, str] = dict()
        self.bids_tags: dict[str, dict] = dict()
        self._metadata: dict[str, dict] = dict()

        # indexed by file_path
        self.bids_paths: dict[str, str] = dict()

        # --- MODIFIED: structured info logging ---
        logger.info(f"BidsDatabase initialized with database containing {len(self.database.tags_by_filepaths)} files")
```
Then at init this happens after setting up the factories:
```
    bold_file_paths_dict: dict[str, list[str]] = collect_bold_files(database, post_processing_factory, feature_factory)
```

## 7. BOLD File Collection (`collect_bold_files`)

The function `collect_bold_files` identifies BOLD files in the dataset, finds associated files
(anatomical T1w, fieldmaps, sbrefs), and resolves duplicate scans.

### 7.1 Inputs

- `database: Database` — The indexed dataset containing file tags and associations.
- `post_processing_factory: PostProcessingFactory` — Factory providing preprocessed BOLD source files.
- `feature_factory: FeatureFactory` — Factory providing BOLD files required for feature computation.

### 7.2 Step 1: Identify BOLD files

`bold_file_paths: set[str] = post_processing_factory.source_files | feature_factory.source_files`

    Collects all BOLD files from post-processing and feature pipelines.

    Initializes bold_file_paths_dict to store BOLD → associated files mapping.

7.3 Step 2: Find associated files for each BOLD

For each bold_file_path:
    Retrieve the subject tag: sub = database.tagval(bold_file_path, "sub").
    Find anatomical T1w images associated with this BOLD file:

`t1ws = database.associations(bold_file_path, datatype="anat", sub=sub)`

    Skip BOLD files without T1w.

`Initialize associated_file_paths = [bold_file_path, *t1ws].`

Collect fieldmaps using collect_fieldmaps(database, bold_file_path) and add to associated files.

Collect SBRef images (if any):

`sbrefs = database.associations(bold_file_path, datatype="func", suffix="sbref", sub=sub)`

    Add SBRefs to associated files.

Store mapping:

    `bold_file_paths_dict[bold_file_path] = associated_file_paths`

7.4 Step 3: Remove BOLD files without associations

`bold_file_paths &= bold_file_paths_dict.keys()`

    Ensures only BOLD files with at least one associated T1w remain.

7.5 Step 4: Check for duplicates by BIDS tags

    Initialize a temporary BidsDatabase and convert each BOLD file to its BIDS path.
    Group BOLD files by identical BIDS paths:

    `bids_dict: dict[str, set[str]] = defaultdict(set)`

    Each key is a BIDS path; value is a set of BOLD files mapping to that path.

7.6 Step 5: Resolve duplicate BOLD files

For each set of files with identical BIDS tags:

    Compute the number of volumes for each scan: nvol(file).
    Select files with the maximum number of volumes.
    If multiple files remain:
        Select the alphabetically last file.

    Log a warning detailing:
        Number of duplicates.
        Which files were excluded.
        Criterion used for selection (longest duration or alphabetically last).

    Remove excluded files from bold_file_paths_dict.

7.7 Step 6: Return mapping

`return bold_file_paths_dict`

    Output format:

{
    "bold_file_path_1": ["bold_file_path_1", "t1w_path", "fmap_path1", ...],
    "bold_file_path_2": ["bold_file_path_2", "t1w_path", "fmap_path2", ...],
    ...
}

    Each BOLD key maps to a list containing itself and associated anatomical/functional files.



---

## 5. BidsDatabase: Building BIDS-Compliant Paths

`BidsDatabase` maps `Database` file paths to BIDS-compliant paths.

### 5.1 BIDS Path Construction

- Uses file tags to generate paths using `build_path` from the BIDS config.
- Handles `task`, `run`, `suffix` adjustments:
  - Non-numeric runs are converted to numeric identifiers for compliance.
  - Fieldmap tasks use `acquisition` instead of `task`.
  - Temporary suffix overrides for lesion masks (`mask` or `roi`) are applied.

### 5.2 Metadata Integration

- `get_bids_metadata(database, file_path)` collects metadata and converts keys to CamelCase.
- Sidecar JSON files are written in the appropriate BIDS folder structure.
- Removes unnecessary files or outdated symlinks.

---

## 6. convert_all: Linking Fmaps to Func

- Iterates over functional files (`bold_paths_dict`) and their associated fmap files.
- Ensures that only `fmap` files not labeled `magnitude1` or `magnitude2` are processed.
- Updates the fmap metadata `IntendedFor` field to include relative BIDS paths of associated functional images.

---

## 7. Logging

- Extensive logging throughout all stages:
  - `_resolve_bids` logs each file, intended_for mapping, and final inferred rules.
  - `Database.index` logs tag additions and intended_for propagation.
  - `BidsDatabase.put` logs tag transformations and path resolutions.
  - `convert_all` logs skipped files and metadata updates.

---

## 8. Summary Workflow

```text
Input Spec / ResolvedSpec
       │
       ├── Non-BIDS → _resolve_fileobj_with_tags → File objects with tags/metadata
       │
       └── BIDS dir → _resolve_bids → File objects + IntendedFor mappings
                      │
                      └─> mappings: fmap → func relationships
       │
       └── ResolvedSpec contains all File objects
                 │
                 └── Database indexes tags, intended_for, allows lookups
                            │
                            └── BidsDatabase generates BIDS paths and sidecars
                                      │
                                      └── convert_all links fieldmaps to functional scans
