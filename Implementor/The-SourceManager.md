The other thing needed to prepare a `Solver` is a
[`SourceManager`](https://godoc.org/github.com/sdboyer/gps#SourceManager),
which is responsible for negotiating all interactions with actual source
repositories, both over the network and on disk. 

While [`SourceManager`](https://godoc.org/github.com/sdboyer/gps#SourceManager)
is an interface, it's not really intended that tools implement their own.
Rather, they should generally use the
[`SourceMgr`](https://godoc.org/github.com/sdboyer/gps#SourceMgr) type provided by `gps`, via [`NewSourceManager`](https://godoc.org/github.com/sdboyer/gps#NewSourceManager). While the
solver never makes an explicit type assertion, it's still fairly tightly
coupled to `SourceMgr` in subtle ways. (The `SourceManager` interface was only really used to
facilitate testing.)

The [[original example|Minimum-Viable-Implementation]] sets up a `SourceMgr` like so:

```go
cache := ".repocache"
sourcemgr, _ := gps.NewSourceManager(NaiveAnalyzer{}, cache, false)
defer sourcemgr.Release()
```
We'll return to `NaiveAnalyzer` in a moment. First, the second parameter:
`cache`.

`gps` needs a lot of information from source repositories to do its work. Some of
that information is VCS-level metadata, but the rest comes from static analysis
of code. Ordinarily, these are things we'd extract from repositories kept on
`$GOPATH`. Unfortunately, that won't work for `gps`.

As it runs, the solver will request information from the `SourceManager` that
requires checking out different versions of code to disk. It has to do this for
a lot of versions, including many that ultimately won't appear in the solution.
This is fine in an isolated cache area that is solely interested in upstream
repository information; we can handle cleanup and errors by blowing away
directories and starting again. Such recourse is not available to us on the
`$GOPATH`, where mutating repositories is a no-no, and they may contain
local-only state. Trying to avoid unintended consequences there is a bottomless
snake pit, so we use the `cache` instead.

Of course, all that repository mutation also makes it tricky for more than one
`SourceMgr` to operate on a given cache dir at a time. To that end, there is a
global lock on the entire cache tree that `NewSourceMgr` takes, and is released
by
[`SourceMgr.Release()`](https://godoc.org/github.com/sdboyer/gps#SourceMgr.Release).
Pass `true` to `NewSourceManager()`'s final `bool` parameter to forcibly
override this lock (if one exists).

While the `SourceManager` interface, and the `SourceMgr` implementation in
particular, is primarily designed to meet the solver's needs, any tool that
needs a `Solver` may well have other uses for it. It's worth exploring the
interface to see what work it might be able to do for you. In particular,
[`ListPackages()`](https://godoc.org/github.com/sdboyer/gps#SourceMgr.ListPackages)
and
[`ListVersions()`](https://godoc.org/github.com/sdboyer/gps#SourceMgr.ListVersions)
may be helpful. If your tool does make its own use of `gps`' `SourceMgr`, make
sure to pass the same instance into `Prepare()` for some easy cache-based
performance gains.

Now, we're ready to look back at `NaiveAnalyzer`, and more generally, [[The ProjectAnalyzer]].
