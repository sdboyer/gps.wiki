Constraint solving as an approach to dependency management is one of those rare
things that's nice in theory, but can be *even nicer* in practice. Constraint
solvers have a general form that suggest a natural architecture for the
software: there's the solver itself, which is basically solving a math problem,
versus the parts responsible for learning about the world and turning it into
the math-y symbols the solver expects. This separation of responsibilities
helps ensure the tail doesn't end up wagging the dog, even as we add
progressively more complex checks to the solver. And indeed, this is gps's
basic architecture:

![Mostest Basic-est Arch](https://cloud.githubusercontent.com/assets/21599/16764295/4892446a-47fb-11e6-9a52-ba56a1fbb423.png)

The [`solver`](https://github.com/sdboyer/gps/blob/master/solver.go) explores
the possible solutions (i.e., which dependencies to use at which versions),
ensuring at each step that all known constraints are met. As it explores, it
asks a
[`SourceManager`](https://godoc.org/github.com/sdboyer/gps#SourceManager) for
information about the world (e.g., what versions of a dep exist, what deps and
constraints does that dep have, etc.) that it needs to continue exploration.
`solver` itself never touches disk or network. It works entirely on
abstractions -
[names](https://godoc.org/github.com/sdboyer/gps#ProjectIdentifier),
[versions](https://godoc.org/github.com/sdboyer/gps#Version), [package names
and import paths as
strings](https://godoc.org/github.com/sdboyer/gps#PackageTree), and others.

![basicest-division](https://cloud.githubusercontent.com/assets/21599/16764296/4892a9a0-47fb-11e6-9a42-04e46d194c3b.png)

This picture is mostly complete, though it's missing one thing - gps also uses
an adapter between `solver` and `SourceManager`, called the
[`bridge`](https://github.com/sdboyer/gps/blob/master/bridge.go). In fact,
`solver` never actually talks to `SourceManager` directly; it only does so
through the `bridge`.

![basic-arch](https://cloud.githubusercontent.com/assets/21599/16764293/488badb2-47fb-11e6-8f5c-91517072f07b.png)

For the most part, the `bridge` just forwards calls from `solver` to
`SourceManager`. The difference is that the `bridge` is focused solely on *this
particular solver run*, with its current inputs - the active project, at some
path on disk, with whatever happens to be in the `vendor/` directory, whether
or not the working copy has changes in it. `SourceManager`, on the other hand,
deals *strictly* with unmodified, upstream code, originally sourced from some
remote repository.

![basic-sources](https://cloud.githubusercontent.com/assets/21599/16764294/4891f758-47fb-11e6-8252-be0347ee98d9.png)

The `bridge` transparently fields calls made from `solver` that deal with the
current/root project, while passing along other requests to the
`SourceManager`. This division not only helps keep the `SourceManager`'s
implementation cleaner, but it also paves the way for two bigger-picture goals:

1. The expensive metadata computed by `SourceManager` can be aggressively
   cached, reused across runs, and potentially even across different tool
   implementations.
2. Because the `SourceManager` deals only with upstream information, we could
   eventually swap in an implementation that uses a central server.

Together, `solver`, `bridge`, and `SourceManager` are gps's three main
components; everything that the engine does can be understood in relation to
them.
