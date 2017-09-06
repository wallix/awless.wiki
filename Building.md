# Building and testing

## Source install

You need first need to [install Go](https://golang.org/doc/install) to build `awless`.

Then, to download awless sources

    go get -u github.com/wallix/awless

## Test

Use Golang 1.9 to run the following test command ignoring `vendor` directory automatically

    $ cd awless
    $ go test -v -race -cover ./...
		
## Build and Run

To run from your local repo:

    $ cd awless
    $ go run main.go list instances

To build a local executable

    $ go build
		
		or
   
    $ GOARCH=amd64 GOOS=linux go build # Cross compilation to Linux amd64
		
Then

    $ ./awless list instances
		
Or if you want to install to your $GOPATH/bin

    $ go install
    $ awless list instances
    