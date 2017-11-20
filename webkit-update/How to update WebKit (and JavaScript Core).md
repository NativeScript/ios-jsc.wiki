# How to update WebKit (and JavaScriptCore)

1. [Choose a stable version to update to](#choose-a-stable-version-to-update-to)
2. [Recreate the release branch by applying patches from SVN](#recreate-the-release-branch-by-applying-patches-from-svn)
3. Tag the new branch with `git tag <tag-name>; git push origin <tag-name>`
4. Merge the tag in the `ios` branch with `git checkout ios; git merge <tag-name>`
5. Manually resolve any conflicts that may have occurred
6. Build, test and fix any errors or bugs which might have been introduced

## Choose a stable version to update to

Choose a stable version from [webkit/releases/Apple](https://trac.webkit.org/browser/webkit/releases/Apple?order=date&desc=1)

## Recreate the release branch by applying patches from SVN

Since all git forks of the [official WebKit repository](https://svn.webkit.org/repository/webkit) lack the releases, tags and branches of the SVN repository we need to manually recreate the chosen version's state by cherry-picking or applying the appropriate patches that have been added to the original repository. This process hasn't been automated yet and must be done manually by following these steps:

1. Find the commit in master where to base the new release branch in git:
	* Open the chosen version from [webkit/releases/Apple](https://trac.webkit.org/browser/webkit/releases/Apple?order=date&desc=1) 
	* Find **each top level** directory's latest commit from Trunk:
		* ![Enter directory](./webkit-update/enter-directory.png)
		* ![Open "Revision Log"](./webkit-update/open-revision-log.png)
		* ![Check "Follow copies"](./webkit-update/follow-copies.png)
		* ![Locate latest commit from Trunk](./webkit-update/latest-from-trunk.png)
		* Write down the ***Revision, Author and Commit Message*** of the last trunk commit
	* After collecting all commits from the directories, find which is latest
	* Locate it in the git repository's master branch and find it's SHA sum. E.g. `git log | grep -C 6 "<commit-message-first-line>"`

2. Create a new branch on top of this commit with `git checkout <latest-master-SHA>; git checkout -b <release-branch-name>`


3. Manually apply the state from the release tag:

	#### Method 1 (preferred) - checkout from svn and copy files
	* Checkout the release tag with `svn checkout 'https://svn.webkit.org/repository/webkit/releases/Apple/<tag-name>' WebKit-SVN`
	* Copy source files inside the `Source` directory of the WebKit submodule `cp -r WebKit-SVN/* <path-to-ios-runtime>/src/webkit/Source/`
	* Review and commit changes in `<path-to-ios-runtime>/src/webkit` stating how they have been obtained in the commit message

	#### Method 2 - Download and apply patches for each of the sub-directories with WebKit Trac
	* From the revision log select the radio buttons of the latest trunk changeset and the latest tagged changesets
	* Click on the **View changes** button
	* Click on **Download in other formats | Unified diff** link at the bottom of the page
	* Edit the file and in order to make the SVN patch format applicable to the git repository, do the following regular expression replacements (tested with Sublime):
		* `Index: rele.*\n.*\n` with ``(empty string)
		* `--- trunk` with `--- a`
		* `\+\+\+ releases/Apple/<release-name>` with `\+\+\+ b/Source`
**Note** Generally, the `.diff` file must be saved with Unix style line endings  but if there are changes in Windows specific files (like the Visual Studio project file), their patches must be extracted in a separate `.diff` file with  Windows style line endings.

		* Save and apply the patch with `git apply --verbose <patch-file-name>`
		* Ensure that the patch has been applied correctly and commit the changes. ***Make sure that the commit message contains the URL from which the patch has been downloaded.***



