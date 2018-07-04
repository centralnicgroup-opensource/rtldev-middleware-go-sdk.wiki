Please read our [Contributing guide lines](https://github.com/hexonet/go-sdk/blob/master/CONTRIBUTING.md) first.

## Requirements

Installed GO on OS-side as described [here](https://golang.org/doc/install). Restart your machine after installing GO.

We suggest to use [Visual Studio Code](https://code.visualstudio.com/) with installed plugins for GO/GOLANG Development described [here](https://code.visualstudio.com/docs/languages/go). VS Studio Code will ask you to install some plugins when you start developing e.g.: gopkgs, goreturns, gocode. Just confirm!
If you prefer any other IDE / Editor, it is fine.

## Clone your fork

Clone the git repository into your standard go folder structure by  `go get github.com/<username>/go-sdk`.

## Pull Request (PR) Procedure
* fork our project and create a new branch.
* [clone]() it and check this branch out
* apply your desired changes / extensions
* commit and push it to remote
* open a pull request (PR)

**We care then about the rest** - no need to worry about things like building current realease and versioning. 

**You can stop here.**

The below sections are just for our reference.
TIA for your PR and thus for your support of this project. As we have further SDKs in other languages, it might take a bit of time to check if we can role out that PR as we want to keep all our SDKs aligned.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/hexonet/go-sdk/tags).

## Releasing

Merge the desired changes in case tests and code validation succeed.
Then create a new tag version by

```bash
git tag -a v1.2.3 master
# please replace the semver version accordingly

git push --tags
# push the tags to remote
```

Create a new release out of that new tag and provide release details about the changes applied in the [git interface](https://github.com/hexonet/go-sdk/releases). In case of breaking changes, describe what has changed and how to migrate.

## Update Changelog

After having changes merged and released, godoc.org should recognize this automatically.



## Development

## Run Tests

Go to subfolder "test" and run `go test`.

### Release an Update

Simply make a PR / merge request.



## Documentation

Run `godoc -http=:6060` on command line and access it via [http://localhost:6060](http://localhost:6060).
Navigate to "packages" > "apiconnector".

Alternative: See our SDK @ [GoDoc.org](https://godoc.org/github.com/hexonet/go-sdk)

## Resources

... the above go documentation server that comes also with further informations around GO.
[Learn Go in Y Minutes](https://learnxinyminutes.com/docs/go/)
[An Introduction to Programming in GO](https://www.golang-book.com/books/intro)
[Go by Example](https://gobyexample.com/)
