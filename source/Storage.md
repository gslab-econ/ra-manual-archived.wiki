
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

All non-diffable files should be added to the git-lfs tracking (e.g., `git lfs track *.pdf`). This will cause git to automatically place these files within git-lfs. Large diffable files should be added to lfs manually (e.g., `git lfs track output/data/somebigfile.txt`). 

The total size of the files within the regular GitHub storage should not exceed 1 GB per repository (including version history). The total size of a repository, including all files in LFS and their version history, should not exceed 5 GB. If a repository uses input or produces output that is larger than this, the large input or output files should be stored separately.

 
#### Google Drive 

We use Google Drive to store large raw and intermediate data files. Raw data files should be changed infrequently, if ever.


##### Basic Workflow 

* Use `gdrive about` to log in your Google Drive account.

Download: 
* `gdrive list -q "name contains ' ' "` to search for the fileID of desired file/directory 
* `gdrive (sync) download ` to download the specific file/directory to the current location (use `sync download` to download directory to directory since `download` will download everything rather than only the new files)

Upload: 
* `gdrive mkdir` to create new subdirectory that will contain the uploaded data
* `gdrive (sync) upload -p ` to upload the file to the parent directory 
* follow the instructions in the permission control section

##### Permission Control

*  The default permission for raw-data directory is **can edit** so that all shared members can add new subdirectories into this folder.
*  Set the stable subdirectories to be **can view**.
*  After uploading data to the new directory, set everyone's permission to be **can view** (including yourself) for that directory and transfer the ownership to MG (you can either transfer ownership using drive itself or [this tool](https://script.google.com/a/macros/carleton.edu/s/AKfycbyyt6S3zgzhDgE_uYwVovtCnreBCjcEbrDz46jmHjErj8r8Mxzv/exec))
*  To edit a stable directory, MG will need to change the permission of that directory from **can view** to **can edit**. Note that all subdirectories of that directory will inherit such change.   

###### Note

* The permission levels from high to low are: **owner**, **edit**, **view**.  When you change yourself to a lower level, you can't go back to the higher level without getting permission from someone at the higher level. 

##### Revision 

`gdrive` does not support revision very well. We will not add setting revision into workflow for now. For more information, one can check on this [summary](https://github.com/gslab-econ/admin/blob/dfe866d5dee62b2a493d2834d9efb31c8bc4f20f/issues/10/admin-10.md). 

##### Subdirectory structure 

Adding a new subdirectory for raw-data should follow the following structure: 
```
raw-data
├── new subdirectory
│   ├── data 
│   ├── orig 
|   └── readme
└── stable subdirectory
```





