# Development Guide
Pblcache is written in Go and if you are new to go, it is *highly* encouraged to take [A Tour of Go](http://tour.golang.org/welcome/1).

### Setup

1. Fork the pblcache Github project
1. Download latest Go to your system
1. Setup your [GOPATH](http://www.g33knotes.org/2014/07/60-second-count-down-to-go.html) environment
1. Type: `go get github.com/pblcache/pblcache`
1. `cd $GOPATH/src/github.com/pblcache/pblcache`
1. `go get -v ./...`

Now you need to setup your repo where you will be pushing your changes into:

1. `git remote add github <<your forked github repo information>>`

For more information about working with Github and Go please visit [blog.campoy.cat](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html).

### Workflow

Here is a guide on how to work on a new patch.  In this example, we will work on a patch called *hellopatch*:

1. `git checkout master`
1. `git pull`
1. `git checkout -b hellopatch`

Do you work here and commit.  Once you are read to push, you will type the following:

1. `git push github hellopatch`

If you have enabled [Travis CI](https://travis-ci.org) on your repo, then the patch will be checked automatically.  When you are satisfied, you may then go to your repo in GitHub.com create a pull request.


