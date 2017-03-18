# Compiling castro

Building castro from source is a very easy process. Binaries for each commit are available from appveyor

### Installing Go

Make sure you have [Go](https://golang.org/) installed. More information about this topic can be found [here](https://golang.org/doc/install/source). You will need to set-up `GOPATH` and `GOROOT` variables on your system.

### Getting castro

You can run `go get github.com/raggaer/castro` to get the latest commit. However it is recommended that you download the latest version source and extract it on `GOPATH/src/github.com/raggaer/castro`

### Building

You need to run `go build github.com/raggaer/castro`