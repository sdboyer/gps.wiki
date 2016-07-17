We've finally got everything prepped - it's time to solve!

```go
solver, _ := gps.Prepare(params, sourcemgr)
solution, err := solver.Solve()
if err == nil {
	os.RemoveAll(filepath.Join(root, "vendor"))
	gps.CreateVendorTree(filepath.Join(root, "vendor"), solution, sourcemgr, true)
}
```
If solving fails, the error returned will (or should - this is an area [we're
working on](https://github.com/sdboyer/gps/issues/20)) describe what caused the
failure. This could be something simple, or something complex. Either way, it's
gps' goal that the error be digestible for users, so sending it back to them in
some form is recommended.

If no error is returned, then the solver found a
[`Solution`](https://godoc.org/github.com/sdboyer/gps#Solution). At this point,
most real tools would probably want to persist the solution, typically in the form of a lock file.

Persistence or no, with the solution in hand, we can write out our dependency tree. The example
implementation does it in-place after blowing away the existing `vendor/`
directory. That's extremely unsafe, of course; real tools will probably want to write out a tree first to a tmp dir, then
swap it in for the existing `vendor/` directory only if doing so caused no errors.

The final boolean parameters to `CreateVendorTree` determines whether or not
`vendor/` directories nested within dependencies should be removed. This should
generally be an aggressive "yes!" - if any code is present in nested vendor
directories, *not* stripping it out will mean the user isn't actually getting
the selected solution.

The only time vendor stripping should create any kind of problem is if
dependencies are storing either modified or just plain not-vendor code under
their `vendor/` directory. There isn't a lot gps can do about this, really,
which is why a foundational assumption of gps is that the `vendor/` directory
is for...uh, upstream vendored code. Nevertheless, this option is available if
the use case demands no stripping, or if the tool has its own version stripping
logic that it prefers to use.
