`gps` provides a trace facility, which generates explanatory output as it moves
through each step in the solving process. You can enable it (and pass the
output straight to `stdout`) like this:

```go
params.Trace = true
params.TraceLogger = log.New(os.Stdout, "", 0)
```
and `gps` will spew forth as it solves. `TraceLogger`
takes a `*log.Logger`; you can redirect that output however you like.

As part of `gps`' goal of making dependency management as not-hellish as
possible, we invest considerable effort in making this trace output
informative. In the future, `gps` may provide a machine-friendly version of it,
but for now, it's meant for human eyes, looking at a terminal. They look
something like this:

```
✓ (root)
| ? attempting github.com/foo/bar (with 1 packages)
| ✓ select github.com/foo/bar at 1.0.0
| | ? attempting bitbucket.org/hinkle/crinkle (with 1 packages)
| | x bitbucket.com/hinkle/crinkle at 1.0.3 not allowed by constraint <=1.0.1:
| | |   <=1.0.2 from root
| | |   <=1.0.1 from github.com/foo/bar at 1.0.0
| | x bitbucket.org/hinkle/crinkle at 1.0.2 not allowed by constraint <=1.0.1:
| | |   <=1.0.1 from github.com/foo/bar at 1.0.0
| | ✓ select bitbucket.org/hinkle/crinkle at 1.0.1
| | | ? attempting github.com/quark/quiggle (with 1 packages)
| | | ✓ select github.com/quark/quiggle at 1.0.0
✓ solve successful
```
_In English: this trace describes a solve run that, after parsing the root
project's code successfully, first looked for a version for
`github.com/foo/bar` and found `1.0.0` acceptable; then it accepted
`bitbucket.org/hinkle/crinkle` at `1.0.1` after rejecting `1.0.3` and `1.0.2`
due to constraints from the root and `github.com/foo/bar`. Finally,
`github.com/quark/quiggle` was attempted, and worked on the first version
tried, `1.0.0`._

Looking at traces for known solver inputs is probably the fastest way to get an
intuitive handle for how `gps` solving works. `gps` includes a
[large](https://github.com/sdboyer/gps/blob/v0.7.0/solve_basic_test.go#L296)
[test](https://github.com/sdboyer/gps/blob/v0.7.0/solve_basic_test.go#L350)
[suite](https://github.com/sdboyer/gps/blob/v0.7.0/solve_bimodal_test.go#L35)
of different inputs with expected outputs. Running them with `go test -v
-short` will include the trace output for each fixture. You can additionally isolate a specific fixture by passing its name, e.g. `go test -v -short -gps.fix="simple dependency tree"`.

That's all the `SolveParameters` - we're ready to [[Prepare a solver!|Preparation-and-Memoization]]
