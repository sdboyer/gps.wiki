The absolute minimum required to get `gps` running looks something like this:

```go
package main

// Drawn from https://github.com/sdboyer/gps/blob/master/example.go,
// which you can build and test out on your own projects. Just don't run it on
// anything with a volatile vendor/ directory - it will be overwritten!

import (
	"go/build"
	"os"
	"path/filepath"
	"strings"

	"github.com/sdboyer/gps"
)

func main() {
	root, _ := os.Getwd()
	srcprefix := filepath.Join(build.Default.GOPATH, "src") + string(filepath.Separator)
	importroot := filepath.ToSlash(strings.TrimPrefix(root, srcprefix))

	params := gps.SolveParameters{
		RootDir:     root,
		ImportRoot:  gps.ProjectRoot(importroot),
	}

	sourcemgr, _ := gps.NewSourceManager(NaiveAnalyzer{}, ".repocache", false)
	defer sourcemgr.Release()

	solver, _ := gps.Prepare(params, sourcemgr)
	solution, err := solver.Solve()
	if err == nil {
		os.RemoveAll(filepath.Join(root, "vendor"))
		gps.CreateVendorTree(filepath.Join(root, "vendor"), solution, sourcemgr, true)
	}
}

type NaiveAnalyzer struct{}

func (a NaiveAnalyzer) GetInfo(path string, n gps.ProjectRoot) (gps.Manifest, gps.Lock, error) {
	return nil, nil, nil
}
```
30 LoC! Hardly a robust or featureful implementation, but not too shabby for a
functioning dependency manager that does the dep-fetching parts of what `go get` does (modulo
arguments), and even does a few things better.

Let's break this down, piece by piece. We'll build up from the simpler parts
into the more complex. First up: [[SolveParameters|Solver-Inputs:-SolveParameters]]!
