One of `gps`' chief goals is that solving should produce a solution that can
actually _build_. To that end, `gps` looks to the source - static analysis of
package import paths - to determine what all packages have to be present in
order for a build to be successful.

For the most part, this works well out of the box. `gps` knows how to ignore
stdlib import paths, the [old unqualified `appengine`
paths](https://github.com/golang/appengine#2-update-import-paths), and some
other common ones. But if your user's project has, either locally or
transitively, import paths that `gps` needs to ignore, then `Ignore` is how you
tell `gps` to do so.

When you tell `gps` to ignore an import path, it's important to remember that `gps`
not only ignores the package at that import path, but it also ignores any new
import paths introduced in that package. There's simply no other way it could
work.

Next: [[Trace and TraceLogger]]
