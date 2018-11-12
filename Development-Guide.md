Please read our [Contributing guide lines](https://github.com/hexonet/go-sdk/blob/master/CONTRIBUTING.md) first.

## Requirements

* Installed [GO/GOLANG](https://golang.org/doc/install). Restart your machine after installing GO.
* Installed nodejs/npm and globally installed module `auto-changelog`. We suggest to use [nvm](https://github.com/creationix/nvm). This is only required in case you plan to generate an updated changelog version.

We suggest to use [Visual Studio Code](https://code.visualstudio.com/) with installed plugins for GO/GOLANG Development described [here](https://code.visualstudio.com/docs/languages/go). VS Studio Code will ask you to install some plugins when you start developing e.g.: gopkgs, goreturns, gocode. Just confirm!
If you prefer any other IDE / Editor, it is fine.

## Run Tests and Source Code Validation

By running:
```bash
./scripts/test-go.sh
./scripts/validate-go.sh
```

## Clone your fork

Clone the git repository into your standard go folder structure by  `go get github.com/<username>/go-sdk`.

## Pull Request (PR) Procedure
* fork our project and create a new branch.
* [clone](https://github.com/hexonet/go-sdk/wiki/Development-Guide#clone-your-fork) it and check this branch out
* apply your desired changes / extensions
* [run tests and source code validation](https://github.com/hexonet/go-sdk/wiki/Development-Guide#run-tests-and-source-code-validation)
* commit and push it to remote. Please follow [these format rules](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines).  We suggest to use [commitizen](https://github.com/commitizen/cz-cli/blob/master/README.md).
* open a pull request (PR) - check results of Travis CI. There are possibly Code issues you can correct.

**We care then about the rest** - no need to worry about things like building current realease and versioning. 

**You can stop here.**

The below sections are just for our reference.
TIA for your PR and thus for your support of this project. As we have further SDKs in other languages, it might take a bit of time to check if we can role out that PR as we want to keep all our SDKs aligned.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/hexonet/go-sdk/tags). New version numbers will be set automatically through npm module `semantic-release` which is part of our CI/CD.

## Releasing

Our Travis CI integration cares about checking the PR for issues. If all looks fine, please care about rebasing to current HEAD of master branch. Now you can merge the PR into master branch. Travis CI and semantic-release care about releasing and uploading. This also includes automatic update of changelog and source code documentation.