_Hi! We're thrilled you're thinking about building a gps-based tool. Feedback on these docs, or the software, is always welcome!_

gps is a library for folks interested in [fully solving the package management problem](https://medium.com/@sdboyer/so-you-want-to-write-a-package-manager-4ae9c17d9527). It's designed to provide a simple API that does the hard work for you, letting you focus on your particular tool's needs instead of the complexities of package management. Specifically, gps answers this question for a tool:

> Given a tree of Go code, the dependencies it transitively imports, and some constraints on which versions of those imported packages are acceptable, what versions - as provided by the repositories containing those packages - of the imports should be used?

There's a lot there, and a lot of it turns on what "should" means. This documentation is written with the goal of explaining how to build tools using gps that let you control how this question gets answered, while still maintaining general compatibility of approach with the rest of the Go ecosystem.

## Minimum Viable gps implementation

Answering the general problem of versioned dependency management is [hard](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem) (though in practice, not pathologically so). Shortcuts can be taken, but they tend to hamper user choice or create brittle dependency ecosystems, and invariably have nasty failure modes. gps attacks the general question, with a constraint solving approach drawn from on a combination of research, demonstrated industry best practice, and good ol' fashioned [borrowing of other peoples' code](github.com/dart-lang/pub), all with a careful eye to meeting the Go ecosystem's specific requirements.

Most importantly, gps strives to hide the complexity of the problem. It provides an implementing tool considerable control, but within a confined set of options. The absolute minimum required to get gps running looks something like this:

```go
package main

// Drawn from https://github.com/sdboyer/vsolver/blob/master/example.go,
// which you can build and test out on your own projects. Don't run it on
// anything with a volatile vendor/ directory!

import (
	"go/build"
	"os"
	"path/filepath"
	"strings"

	"github.com/sdboyer/gps"
)

func main() {
	// Operate on the current directory
	root, _ := os.Getwd()
	// Assume the current directory is correctly placed on a GOPATH, and derive
	// the ProjectRoot from it
	srcprefix := filepath.Join(build.Default.GOPATH, "src") + string(filepath.Separator)
	importroot := filepath.ToSlash(strings.TrimPrefix(root, srcprefix))

	// Set up params, including tracing
	params := gps.SolveParameters{
		RootDir:     root,
		ImportRoot:  gps.ProjectRoot(importroot),
		Trace:       true,
		TraceLogger: log.New(os.Stdout, "", 0),
	}

	// Set up a SourceManager with the NaiveAnalyzer
	sourcemgr, _ := gps.NewSourceManager(NaiveAnalyzer{}, ".repocache", false)
	defer sourcemgr.Release()

	// Prep and run the solver
	solver, _ := gps.Prepare(params, sourcemgr)
	solution, err := solver.Solve()
	if err == nil {
		// If no failure, blow away the vendor dir and write a new one out,
		// stripping nested vendor directories as we go.
		os.RemoveAll(filepath.Join(root, "vendor"))
		gps.CreateVendorTree(filepath.Join(root, "vendor"), solution, sourcemgr, true)
	}
}

type NaiveAnalyzer struct{}

func (a NaiveAnalyzer) GetInfo(path string, n gps.ProjectRoot) (gps.Manifest, gps.Lock, error) {
	return nil, nil, nil
}
```
30 LoC! Hardly a robust or featureful implementation, but not too shabby for a functioning dependency manager that does the meat of what `go get` does (modulo arguments), plus a few things better.

Let's break this down, piece by piece. We'll build up from the simpler parts into the more complex. First up: [[SolveParameters|Solver Inputs: SolveParameters]].
