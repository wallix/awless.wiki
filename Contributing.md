# Building `awless` and contributing

## Source install

You need first need to [install Go](https://golang.org/doc/install) to build `awless`.
Then, to download awless sources

    go get github.com/wallix/awless

## Test

    $ cd awless
    $ go test -race -cover ./...
		
or (faster) if you have `govendor` (`get -u github.com/kardianos/govendor`)

		$ govendor test +local

## Build and Run

To run from your local pulled repo

    $ go run main.go list instances

To build a local executable

		$ go build .
		
		or
		
		$ GOARCH=amd64 GOOS=linux go build . # Cross compilation to Linux amd64
		
Then

		$ ./awless list instances
		
Or if you want to install to your $GOPATH/bin

		$ go install
		$ awless list instances

## About

`awless` is an open source project created by Henri Binsztok, Quentin Bourgerie, Simon Caplette and François-Xavier Aguessy at Wallix.
`awless` is released under the Apache License and sponsored by [Wallix](https://github.com/wallix).