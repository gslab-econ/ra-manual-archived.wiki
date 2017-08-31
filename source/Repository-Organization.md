
Our standard repository template can be found at https://github.com/gslab-econ/template. 

### Naming convention

New repositories, data directories, etc. should be named using the lowercase alphabet and underscores (no hyphens). 

### readme.md

 * All repositories should be self-contained. As such, the readme should include all information required to setup and run the directory. This includes any GSLab standard build software or environment settings and all non-standard build software or environment settings. 

### /source/ and /build/

 * The `source` and `build` directories typically have a parallel structure (i.e. a subdirectory or file in `source` should typically appear in the same relative location in `build`, and any code run from `source` should typically send some output to its corresponding `output` subdirectory). 

 * All external data/files should be placed in `build/externals` when downloaded. This `build/externals` directory is not cached (see below with regards to caching).

 * There are three primary methods of populating `build/externals` (in decreasing robustness):
    * Download the data from its source (DropBox, Google Drive, SVN, etc.) in a revision-stable manner.
    * Point to a locally synced version of the data source and (optionally) check that it is up-to-date.
    * Point to a local directory; in this case, the user must verify that the local data's version is correct.

### /source/lib/

 * We use the `/source/lib/` directory (if necessary) to store code that is used in more than one location within the repository. Code in the lib repository should be unit tested. If the code will be used in more than one repository, it should be moved to the appropriate code library.

 * The `/source/lib/` directory should be committed to the GitHub repository for versioning.

### cache directory

 * Scons allows users to point towards a [cache](http://scons.org/doc/2.0.1/HTML/scons-user/c4213.html) of already built targets. This is used to speed up builds when certain targets have long development times.

### /release/

 * The final 'output' of a repository should be [installed](http://scons.org/doc/1.2.0/HTML/scons-user/c2848.html) into `/release/`. 

 * Large files should be put into `/release/lg/`, where they will not be versioned. Small files should be put in `/release/` or subfolders and versioned with git(-lfs).

 * Every time an issue branch is merged into a `master` branch, the `source` and `release` folders should agree. However, in issue branches, change to the release files should typically not be committed unless necessary. There are two ways to accomplish this:
    * `scons mode=dev` or
    * do not `git add` the `/release/` subdirectory in an issues branch.

 * Whenever an issue branch is merged into a master branch, a 'release' should be made by creating a GitHub tag with the issue branch's name and uploading the current `/release/` folder to Drive/Dropbox.

### /issues/

 * The `/issues/` directory is discussed in the Issues section on the Task page of this manual's Project Management section.

### Code libraries

 * Some repositories in GSLab hold code for use across multiple repositories and projects. We refer to these repositories as code libraries. Some examples are `gslab_r`, `gslab_python`, and `gslab_stata`. 

 * It is important that our code libraries maintain stable and usable code because it may be drawn on by any user at any time. We accomplish this by following a standard set of conventions. 

      * Inside a code library, each package is stored in its own directory. By default we give the package directory the same name as the package. 

      * We use a single master branch to store the most recent stable version of all packages in a code library. We create one development branch from the master branch to store modifications that will be included in the next release of a package. Each development branch should be named `development_packagename`. Upon merging from the development branch to the master branch, the final commit should be given an annotated tag following [semantic versioning](http://semver.org/) guidelines.

      * To edit the code in a package we create a new issue-specific branch from the development branch. The default name scheme is `development_packagename_issue###` and follows GSLab conventions. Once the issue is resolved, we merge the issue specific branch back into the development branch, update the version, and await the next release. All code in the master and development branches should always run without errors. 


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
