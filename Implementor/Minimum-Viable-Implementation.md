Answering the general problem of versioned dependency management is
[hard](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem) (though in
practice, not pathologically so). Shortcuts can be taken, but they tend to
hamper user choice or create brittle dependency ecosystems, and invariably have
nasty failure modes.

Consequently, gps attacks the general question through a constraint
solving approach drawn from a combination of research, demonstrated industry
best practice, and good ol' fashioned [borrowing of other peoples'
code](github.com/dart-lang/pub), all with a careful eye to meeting the Go
ecosystem's particular requirements.

Most importantly, `gps` strives to hide the complexity of the problem. It
provides an implementing tool considerable control, but within a confined set
of choices that help keep the problem sane.

The absolute minimum required to get `gps` running looks something like this:

```go
package main

// Drawn from https://github.com/sdboyer/vsolver/blob/master/example.go,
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
functioning dependency manager that does the meat of what `go get` does (modulo
arguments), and even a few things better.

Let's break this down, piece by piece. We'll build up from the simpler parts
into the more complex. First up: [[SolveParameters|Solver-Inputs:-SolveParameters]]!
