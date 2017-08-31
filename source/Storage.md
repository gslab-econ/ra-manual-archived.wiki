
The way we set up storage is based on an important principle: Any task you work on should be either completed (all files are clean, documented, and checked into the system ready for others to use them) or abandoned (all files deleted), but never left indefinitely in a half-finished state. This will be easy if you structure your work in discrete chunks and follow the rules of organization, documentation, commenting, etc. as you go.

### Main locations

#### GitHub

GitHub is our main storage location for code and small data files.

There are two ways of storing something on GitHub: regularly within the repo and in [git-lfs](https://git-lfs.github.com/).

The following types of files are the __only__ files that can be stored regularly in the GitHub repository:
 - Diffable files (.txt, .csv, .R, .do, etc.) that are under 5 MB.

The following files can be stored in git-lfs:
 - Files that are not diffable (binaries, such as: .pdf, .dta, .rds, etc.)
 - Diffable files that are over 5 MB.

All non-diffable files should be added to the git-lfs tracking (e.g., `git lfs track *.pdf`). This will cause git to automatically place these files within git-lfs. Large diffable files should be added to lfs manually (e.g., `git lfs track build/data/somebigfile.txt`). 

The total size of the files within the regular GitHub storage should not exceed 1 GB per repository (including version history). The total size of a repository, including all files in LFS and their version history, should not exceed 5 GB. If a repository uses input or produces output that is larger than this, the large input or output files should be stored separately.

 
#### Dropbox

We use Dropbox to store large raw and intermediate data files and [`rclone`](https://rclone.org/) to access them. Raw data files should be changed infrequently, if ever. 

##### Basic structure

We use the `gslab_data` directory as our primary storage location. Two subdirectories, `raw` and `intermediate` are used for raw and intermediate files. New subdirectories added to `raw` should have the following top-level structure

```
raw
├── new subdirectory
│   ├── orig
│   ├── data
│   ├── source
│   ├── docs
│   └── README
└── stable subdirectory
```
- `orig` stores the original dataset that needs cleaning. No edits should be made to the dataset in `orig` prior to storing.
- `data` stores the original dataset that does not need cleaning, or the cleaned dataset from `orig`, together with a [`provenance`](https://github.com/gslab-econ/ra-manual/wiki/Storage#provenance) file that records the status of this directory.
- `source` contains an optional cleaning script that involves some light cleaning steps and a `make.py` that executes the cleaning script and produces the `provenance` for `data`. The cleaned dataset and the `provenance` should be sent to `data`. If no clean step is needed, `make.py` only produces the `provenance`.
- `docs` contains documentation related to the raw data, including codebooks, licenses, email correspondence, etc, or any detailed information not suitable for a [`README`](https://github.com/gslab-econ/ra-manual/wiki/Storage#readme). If no such files or information exist, this directory can be omitted.

The minimum structure would be `data`, `source`, and `README`, when no cleaning is needed and no additional documentation exists. Any further cleaning or analysis should be in a different repository (git-versioned), pulling things from `data`. This pull should include the `provenance` file together with the dataset.

We also use a `Temporary file share` to pass large temporary files and directories between one another when nececssary. Nothing in this directory should be considered stable by default.

##### README

A `README` should always exist at the top level of a sub-directory in `raw`. It contains the following information:
- Overview: A one-sentence description of the dataset.
- Description: A detailed description of the contents of `orig` and `data`, and what changes the cleaning step makes (if any).
- Source: A description of when, where, how and by whom the dataset is obtained. The goal is that anyone who follows these instructions exactly and has the right access should be able to obtain the dataset.
- Notes: Other related notes not falling into the above categories.

##### Provenance

A `provenance` file should always exist in `data` for a sub-directory in `raw`. It should be created by code in `gslab_scons` and contain the following information:

- A GSLab signature, the name of the directory, and when appropriate GitHub release information.  
- A summary of the directory information, including the size, the total number of files, the last modification time, and the [checksum](https://en.wikipedia.org/wiki/Checksum) of the whole directory.
- A copy of the `README`
- A summary of the information for each file in the directory with an upper limit on the number of files. The information should include the file name, the size, the last modification time, and the checksum of each file.
- `provenance` files for all external resources are appended to the sub-directory's `provenance` file.

##### Permission control

*  The default permission for the `gslab_data`, `raw`, and `intermediate` directories is *can edit* so that all shared members can add new subdirectories in this folder.
*  Set stable subdirectories to *can view*.
*  To edit a stable directory, an administrator (MG, JMS, or an RA with admin responsibilities)  will need to change the permission of that directory from **can view** to **can edit**. Note that all subdirectories of that directory will inherit such change.

##### Storage and revisions 

We have theoretically unlimited potential storage on Dropbox, but our capacity at any point in time is limited. Before adding new assets, check that they will not exceed the cap. If they will exceed the cap—or if we seem to be running low on storage space—contact MG.    

Dropbox supports unlimited version history for all files, unless the history is explicitly deleted. We should always use the most up-to-date version of each file. If there is an error with the most recent version, it should be fixed (possibly using the version history).

#### Data transfer

When we want to call externals files whose paths are user-specific, we store the local path to the external files in a [YAML](https://en.wikipedia.org/wiki/YAML) file, which can be loaded by most softwares. An example is
```
raw: /Users/Example_User/Dropbox/gslab_data/raw/data
derived: /Users/Example_User/Dropbox/gslab_data/derived/data
```
