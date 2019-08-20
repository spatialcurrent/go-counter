[![Build Status](https://travis-ci.org/spatialcurrent/go-counter.svg)](https://travis-ci.org/spatialcurrent/go-counter) [![Go Report Card](https://goreportcard.com/badge/spatialcurrent/go-counter)](https://goreportcard.com/report/spatialcurrent/go-counter)  [![GoDoc](https://godoc.org/github.com/spatialcurrent/go-counter?status.svg)](https://godoc.org/github.com/spatialcurrent/go-counter) [![license](http://img.shields.io/badge/license-MIT-red.svg?style=flat)](https://github.com/spatialcurrent/go-counter/blob/master/LICENSE.md)

# go-counter

# Description

**go-counter** is a library to calculate a frequency histogram of values.

# Usage

### Go

You can import **go-counter** as a library with:

```go
import (
  "github.com/spatialcurrent/go-counter/counter"
)
```

See [counter](https://godoc.org/github.com/spatialcurrent/go-counter/pkg/counter) in GoDoc for information on how to use Go API.

### CLI



# Testing

To run Go tests use `make test` (or `bash scripts/test.sh`), which runs unit tests, `go vet`, `go vet with shadow`, [errcheck](https://github.com/kisielk/errcheck), [ineffassign](https://github.com/gordonklaus/ineffassign), [staticcheck](https://staticcheck.io/), and [misspell](https://github.com/client9/misspell).

# Contributing

[Spatial Current, Inc.](https://spatialcurrent.io) is currently accepting pull requests for this repository.  We'd love to have your contributions!  Please see [Contributing.md](https://github.com/spatialcurrent/go-counter/blob/master/CONTRIBUTING.md) for how to get started.

# License

This work is distributed under the **MIT License**.  See **LICENSE** file.
