`ToChange`, `ChangeAll`, and `Downgrade` properties work in tandem with root
`Lock` data to determine how much, and what kind, of change should be allowed
in solving.

As a general rule, if your tool has `Lock` data available for the root project,
you should always include it in the `SolveParameters`. This is true even when
your user wants to update - they've run something like `<yourtool> update
github.com/foo/bar`. To fulfill that user intent, pass that information along
via `SolveParameters.ToChange`:

```go
// Imagine we're building on the previous params
params.ToChange = []gps.ProjectRoot{
	"github.com/foo/bar",
}

solver, _ := gps.Prepare(params, sourcemgr)
solution, fail := solver.Solve()
```
By putting the `ProjectRoot` that we want to unlock into the `ToChange` slice,
we bypass the information from the lock and allow `github.com/foo/bar` to
update to whatever its `master` branch points to at the moment we happened to
check.

The other option is using the global setting:

```go
params.ChangeAll = true
```

Solving here would have the same effect on our version of `github.com/foo/bar`,
but is generally more appropriate to use when the user has issued a command
equivalent to `<tool> update --all` or `<tool> update` (without any projects specified).

In most cases, setting `ChangeAll` to `true` has the same effect as passing a list of
all `ProjectRoot`s in the lock to `ToChange`. There are some subtle
differences, however, and it's preferable - not to mention easier - to only use
`ChangeAll` if the user has explicitly requested a global update.

One other note: `ToChange` and `ChangeAll` are named as they are, rather than
`ToUpgrade` and `UpgradeAll`, because your tool can control the direction of
change, up or down, with the `Downgrade` property. (It's `Downgrade`, rather
than `Upgrade`, so that the zero value corresponds to the common case -
upgrading.)

Keep in mind that, this only applies when dependencies are tagged with valid
semver tags, and semver range constraints are applied - in such cases, `gps` will
work from the bottom of the constrained range, rather than the top. The PHP
community has found this capability useful in CI for ecosystem robustness;
turning that flag on and quickly running tests can help users ensure their
constraint ranges are honest.

Next: [[Ignoring Packages]]
