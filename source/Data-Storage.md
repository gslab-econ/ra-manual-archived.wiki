### Raw data protocol

Every subdirectory with raw data should have the following structure, whether on GitHub, Dropbox, or elsewhere. We use this structure to keep our raw data organized and easy to search through. It also helps us maintain and evaluate the integrity of our data, whether stored raw or exported to other locations.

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

#### README

A `README` should always exist at the top level of a subdirectory in `raw`. It contains the following information:
* Overview: A one-sentence description of the dataset.
* Description: A detailed description of the contents of `orig` and `data`, and what changes the cleaning step makes (if any).
* Source: A description of when, where, how and by whom the dataset is obtained. The goal is that anyone who follows these instructions exactly and has the right access should be able to obtain the dataset.
* Notes: Other related notes not falling into the above categories.

#### Provenance

A `provenance` file should always exist in `data` for a subdirectory in `raw`. It should be created by the function `make_provenance()` in `gslab_scons` and contain the following information:

* A GSLab signature, the name of the directory, and (when appropriate) GitHub release information.  
* A summary of the directory information including the size, the total number of files, and the last modification time.
* A copy of the `README`.
* A summary of the information for each file in the directory in |-delimited format, with an upper limit on the number of files. We record each file's path, size, last modification time, and optionally [checksum](https://en.wikipedia.org/wiki/Checksum).
* `provenance` files for all external resources are appended to the subdirectory's `provenance` file.
* Do not edit the `provenance` file by hand.
