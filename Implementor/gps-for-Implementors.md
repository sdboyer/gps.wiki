_Hi! We're thrilled you're thinking about building a tool with `gps`. Feedback
on these docs, or the library itself, is always welcome!_ 🎉 

`gps` is a library for folks interested in [fully solving the package management
problem](https://medium.com/@sdboyer/so-you-want-to-write-a-package-manager-4ae9c17d9527).
It's designed to provide a simple API that does the hard work for you, letting
you focus on your particular tool's desired workflows and UX instead of the writhing complexities of
package management. Specifically, `gps` answers this question for a tool:

> Given a tree of Go code, the dependencies it transitively imports, and some
> constraints on which versions of those imported packages are acceptable, what
> versions - as provided by the repositories containing those packages - of the
> imports should be used?

There's a lot there, and a lot of it turns on what "should" means. This
documentation is written with the goal of explaining how to build tools using
`gps` that let you control how this question gets answered, while still
maintaining general compatibility of approach with the rest of the Go
ecosystem.

Note that, before going much further, it might be worth reading the [[introduction|Introduction-to-gps]], if you haven't already.

Next: [[Minimum Viable Implementation]]
