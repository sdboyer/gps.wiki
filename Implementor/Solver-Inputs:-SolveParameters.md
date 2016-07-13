The
[`SolveParameters`](https://godoc.org/github.com/sdboyer/gps#SolveParameters)
struct holds all the arguments and options your tool provides to `gps`. The
properties here determine both what data a solver will operate on, as well as
control over some of its internal solving behaviors.

However, the only two required properties are the ones we see here:

```go
root, _ := os.Getwd()
params := gps.SolveParameters{
	RootDir: root,
	ImportRoot: gps.ProjectRoot("github.com/sdboyer/example-project"),
}
	
solver, _ := gps.Prepare(params, sourcemgr)
```
`RootDir` is the root filesystem path of the project on which you want `gps` to
operate, so `os.Getwd()` makes at least some sense for a naive case. It's
probably wise, though not currently required, that your tool ensure that
`RootDir` points to a directory under an active `$GOPATH`. It's also probably
wise that the tail portion of `RootDir`, trimmed of `$GOPATH/src`, be the same
as `ImportRoot`.

`ImportRoot` is a
[`ProjectRoot`](https://godoc.org/github.com/sdboyer/gps#ProjectRoot) - just a
type alias for `string` - but a crucial concept in `gps`, as the docs indicate.
`gps` relies heavily on the idea of "projects" - trees of packages, all of
which are to be covered by a single `vendor/` directory. `ProjectRoot` is the
import path at the root of that tree. So, if we were to stop using `os.Getwd()`
and explicitly set `RootDir`, our `SolveParameters` might look like this:

```go
params := gps.SolveParameters{
	RootDir: "/home/sdboyer/go/src/github.com/sdboyer/example-project",
	ImportRoot: gps.ProjectRoot("github.com/sdboyer/example-project"),
}
	
solver, _ := gps.Prepare(params, sourcemgr)
```
Almost everywhere that `ProjectRoot` is used in `gps`, it _must_
correspond not only to the root of a project, but also to the root of a
repository. This restriction may be relaxed in the future, but for now, assuming that project
root == repository root avoids a whole bunch of classes of problems.

The only
exception to this rule is the situation we're looking at right now: when
declaring the project for which we're solving, it's OK for it not to be at a
repository root. The only catch is, if your users want to make their project
consumable as a dependency, then the project root must be the repository root.
So, this restriction is probably fine for end-of-the-import-line projects or
company-internal monorepos.

Next up is meatier stuff: [[Manifests and Locks]].
