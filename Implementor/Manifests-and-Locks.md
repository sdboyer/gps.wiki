Now, the fun stuff.

`gps` aims to make as few assumptions as possible, but package management is
hard, and some assumptions are unavoidable. One of `gps`' primary assumptions is
that there are two types of metadata that describe a project/package tree:

* [`Manifests`](https://godoc.org/github.com/sdboyer/gps#Manifest) are
  primarily for expressing version constraints on dependencies. They do so by
  providing lists of
  [`ProjectConstraints`](https://godoc.org/github.com/sdboyer/gps#ProjectConstraint).
  Manifests are the single most important **input** to a `gps` solver.
* [`Locks`](https://godoc.org/github.com/sdboyer/gps#Lock) describe an exact,
  reproducible build. Locks are the
  [`Solution`](https://godoc.org/github.com/sdboyer/gps#Solution) a `gps` solver
  returns - its **outputs**. However, locks can also act as supplemental
  inputs.

While `gps` does define interfaces that a tool must implement, it does not care
where a tool gets the information from. It's probably a good idea to represent
these as files contained within the project tree; for example, glide's manifest
is [`glide.yaml`](https://glide.readthedocs.io/en/latest/glide.yaml/), and its
lock is [`glide.lock`](https://glide.readthedocs.io/en/latest/glide.lock/); its
[`Config`](https://godoc.org/github.com/Masterminds/glide/cfg#Config) and
[`Lock`](https://godoc.org/github.com/Masterminds/glide/cfg#Lock) types, which
handle those files, implement `gps`' `Manifest` and `Lock`, respectively. (At least, once [gps is merged in](https://github.com/Masterminds/glide/pull/384))

## `Manifests`

In [[the example|Minimum-Viable-Implementation]], we included neither a
`Manifest` nor a `Lock`. This works - `gps` will simply treat every external
import of the root project as
[having no version constraint]((https://godoc.org/github.com/sdboyer/gps#Any)) - but for a
real case, omitting at least a `Manifest` sorta misses the point of using `gps`.

OK, back to examples: let's say the project we're operating on imports
`github.com/foo/bar`, and we only want to accept the `master` branch for it.
This manifest expresses that requirement:

```go
m := gps.SimpleManifest{
	Deps: []gps.ProjectConstraint{
		{
			Ident: gps.ProjectIdentifier{
				// The project root to which the constraint applies
				ProjectRoot: gps.ProjectRoot("github.com/foo/bar"),
			},
			// The constraint itself - a branch named master
			Constraint: gps.NewBranch("master"),
		},
	},
}
```
[`Constraints`](https://godoc.org/github.com/sdboyer/gps#Constraint) themselves
are mostly what meets the eye - they only allow versions of a certain type
through. There's a little more to
[`ProjectIdentifiers`](https://godoc.org/github.com/sdboyer/gps#ProjectIdentifier),
though. They're another layer atop of `ProjectRoot`s, which are in turn a layer
on top of plain old import paths.

### `ProjectIdentifier`

`ProjectIdentifiers` allow you to designate
an alternate network location from which a given root import path should be
fulfilled:

```go
gps.ProjectIdentifier{
	ProjectRoot: gps.ProjectRoot("github.com/foo/bar"),
	NetworkName: "github.com/sdboyer/bar",
}
```
This tells `gps` that we want to fulfill import requiremnts from the tree of
`github.com/foo/bar` by sourcing it from (what is presumably) a fork. You can
also specify the exact URL: 

```go
gps.ProjectIdentifier{
	ProjectRoot: gps.ProjectRoot("github.com/foo/bar"),
	NetworkName: "git@github.com:sdboyer/bar",
}
```
If `NetworkName` is not specified, then it is inferred from `ProjectRoot`. Thus, these are equivalent:

```go
gps.ProjectIdentifier{
	ProjectRoot: gps.ProjectRoot("github.com/foo/bar"),
}
gps.ProjectIdentifier{
	ProjectRoot: gps.ProjectRoot("github.com/foo/bar"),
	NetworkName: "github.com/foo/bar", // specifying this is unnecessary and redundant
}
```
Manifests also allow you to express test-only dependency constraints. The
mechanics are essentially the same - build up a `[]gps.ProjectConstraint` - but
test imports and constraints are only incorporated if a flag explicitly
indicates they should be. For now, that flag is not accessible to tools; `gps`
hardcodes it to only be enabled for the root project's test dependencies.
(That'll make more sense when we get to `Analyzer`, later on.)

## `Lock`

While locks are solver outputs, they do play some role as solver inputs, as
well. When a root lock is present, the solver will attempt to preserve the
exact versions specified in the lock. This is the main strategy `gps` relies on
to minimize changes in the depgraph.

Let's say that we'd already solved for `github.com/foo/bar`, and thus had some
`Lock` information available. Real implementations would likely have their own
type, but we can use
[`gps.SimpleLock`](https://godoc.org/github.com/sdboyer/gps#SimpleLock) for
now:

```go
// the root import path, again
rootimport := gps.ProjectRoot("github.com/foo/bar")
// the revision of it that we want
version := gps.Revision("af281525a8a371ca6929f63c88e569c1c62137ed")
// the network name (here, we're getting it from a fork)
url := "github.com/sdboyer/bar"
// a list of contained packages that are actually imported
pkgs := []string{"github.com/foo/bar"}


l := gps.SimpleLock{
	{
		gps.NewLockedProject(rootimport, version, url, pkgs)
	}
}
```
_Note:
[`LockedProject`](https://godoc.org/github.com/sdboyer/gps#LockedProject)
instances must be created by
[`NewLockedProject()`](https://godoc.org/github.com/sdboyer/gps#NewLockedProject).
This is done to ensure data consistency: passing a nil `Version` causes a
panic._

We can specify any type of version for a `LockedProject`:

```go
// v1.0.0 is a valid semver version; this creates a semver version
semver := gps.NewVersion("v1.0.0")
// "some-ol-tag" is not valid semver; this creates a 'plain' version
plainver := gps.NewVersion("some-ol-tag")
// "master" branch version
branch := gps.NewBranch("master")
// revision
revision := gps.Revision("af281525a8a371ca6929f63c88e569c1c62137ed")
```
The preference here is strongly for `Revision`s - being immutable, they provide
the greatest assurance of a reproducible build. For `gps` to really properly
avoid changes, though, _both_ revision and version are needed. Given our
example input manifest, that would look like this:

```go
pair := gps.NewBranch("master").Is("af281525a8a371ca6929f63c88e569c1c62137ed")
```
Finally, wrapping the manifest and lock up together, we create our
`SolveParameters`, then prepare and execute a solver run:

```go
manifest := gps.SimpleManifest{
	Deps: []gps.ProjectConstraint{
		{
			Ident: gps.ProjectIdentifier{
				ProjectRoot: gps.ProjectRoot("github.com/foo/bar"),
			},
			Constraint: gps.NewBranch("master"),
		},
	},
}

lock := gps.SimpleLock{
	gps.NewLockedProject(
		gps.ProjectRoot("github.com/foo/bar"),
		gps.NewBranch("master").Is("af281525a8a371ca6929f63c88e569c1c62137ed"),
		"github.com/sdboyer/bar",
		[]string{"github.com/foo/bar"},
	),
}

params := gps.SolveParameters{
	RootDir: "/home/sdboyer/go/src/github.com/sdboyer/example-project",
	ImportRoot: gps.ProjectRoot("github.com/sdboyer/example-project"),
	Manifest: manifest,
	Lock: lock,
}

solver, _ := gps.Prepare(params, sourcemgr)
solution, fail := solver.Solve()
```
Turns out, for this particular case, it is *not possible* that the solver could
return a [`Solution`](https://godoc.org/github.com/sdboyer/gps#Solution) where
the version of `github.com/foo/bar` changed. The exact reason why is
complicated, but - barring a `gps` bug - even if the `master` branch of
`github.com/foo/bar` has new commits, and even if our `example-project`'s
source was importing thirty new projects, either the solver would return a
`Solution` with rev `af28152`, or solving would fail.

That's a pretty strong guarantee, but an important one for users of your tool:
locked versions change only if there's absolutely no other choice.

Unless, of course, the user _wants_ them to change. [[That's up next!|ToChange,-ChangeAll,-and-Downgrade]]
