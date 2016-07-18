_Why, oh **why**, would you write a package management library?!?_

Because it's what the Go ecosystem needs right now.

There are [scads of
tools](https://github.com/golang/go/wiki/PackageManagementTools) out there, each
tackling some slice of the Go package management domain. Some handle more than
others, some impose more restrictions than others, and most are mutually
incompatible (or mutually indifferent, which amounts to the same). This
fragments the Go FLOSS ecosystem, harming the community as a whole.

As in all epic software arguments, some of the points of disagreement between
tools/their authors are a bit silly. Many, though, are based on legitimate
differences of opinion about what workflows, controls, and interfaces are
best to give Go developers.

Now, we're certainly no less opinionated than anyone else. But part of the
challenge has been that, with a problem as
[complex](https://medium.com/@sdboyer/so-you-want-to-write-a-package-manager-4ae9c17d9527)
as package management, subtle design decisions made in pursuit of a particular
workflow or interface can have far-reaching effects on architecture, leading to
deep incompatibilities between tools and approaches.

We believe that many of [these
differences](https://docs.google.com/document/d/1xrV9D5u8AKu1ip-A1W9JqhUmmeOhoI6d6zjVwvdn5mc/edit?usp=sharing)
are incidental - and, given the right general solution, reconcilable. `gps` is
our attempt at such a solution.

By separating out the underlying problem into a standalone library, we are
hoping to provide a common foundation for different tools. Such a foundation
could improve interoperability, reduce harm to the ecosystem, and make the
communal process of figuring out what's right for Go more about collaboration,
and less about fiefdoms.
