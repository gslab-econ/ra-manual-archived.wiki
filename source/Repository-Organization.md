
This page outlines how repositories for projects should be organized. By default, each project should have one repository with clearly documented dependencies between its directories and to external sources.

### Directories

We use a standard set of directories in each repository. Each directory has a standard purpose and storage location across repositories. The following repository organization will appear in almost every repository:
```
readme.md
source
output
lib
data
results
issues 
```

#### readme.md

All repositories should be self-contained. As such, the readme should include all information required to setup and run the directory. This includes any GSLAB standard build software or environment settings and all non-standard build software or environment settings. 

#### source and output

The `source` directory stores code specific to a given subtopic or a task.  In `output`, we store log files and small outputs from the code in `source`. These two directories have a parallel structure. Any subdirectory or file in `source` should appear in the same relative location in `output`. And any code run from `source` should send some output to the `output` subdirectory in the same location. 

Most repositories will contain at least two subdirectories in `source` and `output`: `data` and `analysis`. 

  *  The code in `source/data` is for the download of data from Google Drive (or other external data locations) and the production of "first-level" intermediate data, which is typically stored in either `output/data` or `data` depending on the size of the files.
  *  The code in `source/analysis` is for the analysis of all intermediate data and the production of "higher-level" intermediate data. The code in `source/analysis` typically writes to `output/analysis` or `results` depending on the size of the files.

Repositories associated with a project involving a paper or talk will also contain `paper` and/or `talk` subdirectories in `source` and `output`.

The `source` and `output` directories should be committed to the GitHub repository for versioning.

#### lib

We use the `lib` directory (if necessary) to store code that is used in more than one location within the repository. Code in the lib repository should be unit tested. If the code will be used in more than one repository, it should be moved to the appropriate code library.

The `lib` directory should be committed to the GitHub repository for versioning.

#### data and results 

The `data` directory stores data that is downloaded from Google Drive (and other external data locations) or produced by code in `source/data`.

The `results` directory stores large output that is produced by code in `source/analysis`.

The `data` and `results` directories should not be commited to GitHub. Currently, time-stamps are used to version control these directories. Current protocol suggests that if `source/analysis` is run and saving output to `results`, it should save output in: 
```
results/analysis/#YEAR#MONTH#DAY:#HOUR#MINUTE#SECOND/
```
and each run is stored in a separate directory based on the time-stamp. The code from `source/analysis` should also be copied to this directory so we know what code produced the output. 

#### issues

The `issues` directory is discussed on the Issues page of the Project management section in the RA manual.

The `issues` directory should be committed to GitHub.


### Code libraries

Some repositories in GSLab hold code for use across multiple repositories and projects. We refer to these repositories as code libraries. Some examples are `gslab_r`, `gslab_python`, `gslab_stata`, and `gslab_latex`. Of these only `gslab_r` and `gslab_latex` are public.

It is important that our code libraries maintain stable and usable code because it may be drawn on by any user at any time. We accomplish this by following a standard set of conventions. 

Inside a code library, each package is stored in its own directory. By default we give the package directory the same name as the package. 

We use a single master branch to store the most recent stable version of all packages in a code library. We create one development branch from the master branch to store modifications that will be included in the next release of a package. Each development branch should be named `development-packagename`. Upon merging from the development branch to the master branch, the final commit should be given an annotated tag following [semantic versioning](http://semver.org/) guidelines.

To edit the code in a package we create a new issue-specific branch from the development branch. The default name scheme is 
```
development-packagename-issue###
```
and follows GSLab conventions. Once the issue is resolved, we merge the issue specific branch back into the development branch, update the version, and await the next release. All code in the master and development branches should always run without errors. 


### Templates 

To create a new repository from the `template` repository, follow the steps below.

1.  Create the new repository w/ appropriate permissions & clone
2.  Prohibit merge commits so that the repository only permits squash merges
3.  Manually copy all files and folders from the template into the new repository, being sure to include the hidden .gitattributes and .gitignore files



The following code can be used to execute the copy

```		
# Run this script from the /template/ directory.		
echo "Enter the new gslab-econ repository's name here."		
read REPO_NAME		
		
cd ..		
		
git clone git@github.com:gslab-econ/$REPO_NAME		
		
# Remove the template's .git repository		
rm -rf  template/.git		
		
cp -a template/ $REPO_NAME/		
		
rm -rf template		
		
cd $REPO_NAME		
		
rm repo_maker.sh		
		
git add .gitignore		
git add .				
		
git commit -m "Initialised repository with the gslab-econ template."		
git push		
```

#### The large template

The `large_template` branch of the `template` repository adds caching and releasing functionalities to the template. This extended template's features allow us to easily save stable releases to GitHub and Google Drive and to cache built content. Caching eliminates the necessity of conducting lengthy rebuilds in new clones; it can also prevent local data builds from becoming obsolete.

The three main directories of the large template are:
- The `build` directory, which is not committed and contains both the output of `source` directories and data retrieved from Google Drive. It holds what would be stored in the `output`, results, and `data` directories discussed above. 
- The `source` directory, which is committed and contains the code that constructs or obtains the contents of `build`. It is like the `source` directory of the small template, but it should also contain the `lib` directory.
- The `release` folder, which is committed and should only store files that we intend to use outside of the repository. Files that are released should be taken from the `build` folder.

The large template should also host an `issues` directory.

This [readme](https://github.com/gslab-econ/template/blob/large_template/README.md) outlines our workflow protocol for repositories based on the large template. 

We can make repositories using the large template in the same way that we use the regular template to initialize new repositories.