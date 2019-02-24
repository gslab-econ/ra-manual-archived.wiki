### Raw data protocol

Every subdirectory with raw data should have the following structure, whether on GitHub, Dropbox, or elsewhere (see "Computing Environment/Storage" for more information). We use this structure to keep our raw data organized and easy to search through. It also helps us maintain and evaluate the integrity of our data, whether stored raw or exported to other locations.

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
- `data` stores the original dataset that does not need cleaning, or the cleaned dataset from `orig`.
- `source` contains an optional cleaning script that involves some light cleaning steps and a `make.py` that executes the cleaning scripts. The cleaned dataset should be sent to `data`. If no cleaning step is needed, then this directory shouldn't exist.
- `docs` contains documentation related to the raw data, including codebooks, licenses, email correspondence, etc, or any detailed information not suitable for a `README`. If no such files or information exist, this directory can be omitted.

The minimum structure would be `data` and `README`, when no cleaning is needed and no additional documentation exists. Any further cleaning or analysis should be in a different repository (git-versioned), pulling things from `data`.

#### README

A `README` should always exist at the top level of a subdirectory in `raw`. [Here](https://github.com/gslab-econ/ad-price-drivers/files/2897478/README.md.zip) is the template of `README`. It contains the following information:
* Overview: A one-sentence description of the dataset.
* Source: A description of when, where, how and by whom the dataset is obtained. The goal is that anyone who follows these instructions exactly and has the right access should be able to obtain the dataset.
* Description: A detailed description of the contents of `orig` and `data`, and what changes the cleaning step makes (if any).
* Notes: Other related notes not falling into the above categories.

#### Archiving of legacy data
Legacy data are stored in `/legacy_raw`, a directory at the same level as `/raw`. The name of the folder should reflect the date on which the data were archived. The folder structure inside `/legacy_raw` should be roughly the same as that inside `/raw`.