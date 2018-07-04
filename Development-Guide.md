# Requirements

Installed GO on OS-side as described [here](https://golang.org/doc/install). Restart your machine after installing GO.

For developers: Visual Studio Code with installed plugin for Go Development described [here](https://code.visualstudio.com/docs/languages/go).
VS Studio Code will ask you to install some plugins when you start developing a .go file e.g.: gopkgs, goreturns, gocode. Just confirm!

## Getting Started

Clone the git repository into your standard go folder structure by  `go get github.com/hexonet/go-sdk`.
We have also a demo app available showing how to integrate and use our SDK. See [here](https://github.com/hexonet/go-sdk-demo).

## Development

## Run Tests

Go to subfolder "test" and run `go test`.

### Release an Update

Simply make a PR / merge request.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/hexonet/go-sdk/tags).

## Documentation

Run `godoc -http=:6060` on command line and access it via [http://localhost:6060](http://localhost:6060).
Navigate to "packages" > "apiconnector".

Alternative: See our SDK @ [GoDoc.org](https://godoc.org/github.com/hexonet/go-sdk)

## Resources

... the above go documentation server that comes also with further informations around GO.
[Learn Go in Y Minutes](https://learnxinyminutes.com/docs/go/)
[An Introduction to Programming in GO](https://www.golang-book.com/books/intro)
[Go by Example](https://gobyexample.com/)
