As we [[already covered|Manifests-and-Locks]], the root project has its
`Manifest` and `Lock` explicitly declared up front as a component of
`SolveParameters`. We need the same information from dependency projects -
primarily the `Manifest` - but it's not possible to pass in that information up
front. Instead, we collect it on the fly, via a
[`ProjectAnalyzer`](https://godoc.org/github.com/sdboyer/gps#ProjectAnalyzer).

`SourceMgr` relies on a `ProjectAnalyzer` in order to fulfill its
[`GetProjectInfo()`](https://godoc.org/github.com/sdboyer/gps#SourceMgr.GetProjectInfo)
method. `SourceMgr` takes care of making sure the requested `Version` of the
repository in question is checked out, then calls the injected
`ProjectAnalyzer.GetInfo()` method with the appropriate `ProjectRoot` (root
import path) and the `path` to the checkout.

```go
type NaiveAnalyzer struct{}

func (a NaiveAnalyzer) GetInfo(path string, n gps.ProjectRoot) (gps.Manifest, gps.Lock, error) {
	return nil, nil, nil
}
```
Returning all nils from the method is basically saying, "no problems, but also,
there are no constraints here - for whatever gps finds in this project's import
graph, any version will do." Clearly not an optimal implementation, but it does
work.

There are several things to keep in mind when implementing a `ProjectAnalyzer`:

* In general, an error should only be returned if the tool detects an actual
  *problem* - e.g., an invalid manifest file. Simply not being able to find
  manifest or lock information should probably return `nil, nil, nil`. You
  could return an error, but doing so eliminates the version from
  consideration, and will likely cause solving to seize up and fail.
* gps caches the results your `ProjectAnalyzer` returns from `GetInfo()` with respect to the revision being analyzed. Thus, `ProjectAnalyzer` implementations
  should be stateless: given the same input code tree, `GetInfo()` should
  always return the same results.
* Tools should generally not be doing any static analysis of source code in
  `GetInfo()`; gps does all the necessary import graph analysis elsewhere.
* Pursuant to the previous, `$GOPATH` does not matter here. The last few
  elements of the root `path` and `ProjectRoot` are unlikely to align in the
  way they would need to if `$GOPATH` were in play.
* Returning a `Lock` from a dependency is worth doing, as gps has a technique
  for using them to further minimize unnecessary change in the depgraph.
* If you're building a tool for public consumption, it should probably
  interoperate with the full range of existing tooling: `glide`, `gb`, `godep`,
  `gpm`, etc. That means learning how to read *their* manifests and/or locks.
  For tools like `godep` that really only have a `Lock`-like concept
  (`Godeps.json`), return it as that: `nil, lock, nil`. **Please, take care with
  this. Failing to do this further fractures our ecosystem.**

`glide`'s implementation is a [good
reference](https://github.com/sdboyer/glide/blob/gps/dependency/analyzer.go),
particularly on the front of interoperating with other tools.

And finally, we're on to [[Solutions and Failures]].
