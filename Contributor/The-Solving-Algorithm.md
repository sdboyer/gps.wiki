The solver is an iterative algorithm.

Probably the easiest way to approach the solving algorithm is by working
backwards from the constraints it's trying to satisfy. To illustrate that, we
need a simple depgraph:

![1-simple](https://cloud.githubusercontent.com/assets/21599/16764407/f81c1c1c-47fb-11e6-9ce7-8a23db0808d1.png)

There's our project's two dependencies, `A`, `B`, and a dependency `C` that's
shared between `A` and `B`. (We'll return later to what exactly this
information is, and where it comes from). The solver's goal is to pick a
version for each of the dependencies that's agreeable for everyone.

Now, while that image suggests we "know" that `A`, `B`, and `C` are the overall
set of requirements, the solver doesn't know that when it starts. It only knows
about direct dependencies, `A` and `B`; `C` is discovered through exploration.
And exploration, in fact, *is* the solving process. Beginning from only the
root project, the solve loop goes roughly like this:

1. [Pick a dependency](https://github.com/sdboyer/gps/blob/0.5.0/solver.go#L256) that
   is required, but for which a version has not yet been selected
2. [Pick a version](https://github.com/sdboyer/gps/blob/0.5.0/solver.go#L598)
   of that dependency (we call ident + version an [`atom`](https://github.com/sdboyer/vsolver/blob/v0.7.0/types.go#L75)) from a [queue of available versions](https://github.com/sdboyer/gps/blob/0.5.0/version_queue.go#L22)
3. [Validate](https://github.com/sdboyer/gps/blob/0.5.0/satisfy.go#L6) that
that atom meets all current constraints
    * This certainly means passing constraints set by other selected atoms, but
      can also include things like ensuring no import cycles would be created
4. If validation succeeds, [select that atom](https://github.com/sdboyer/gps/blob/0.5.0/solver.go#L288), and proceed to
the [queue of required, but not-yet-selected dep](https://github.com/sdboyer/gps/blob/0.5.0/selection.go#L146)
   * Selecting the atom also means [adding any new dependencies](https://github.com/sdboyer/gps/blob/0.5.0/solver.go#L929-L943)
     it introduces to the unselected queue
5. If it does not, [try validation with the next version](https://github.com/sdboyer/gps/blob/0.5.0/solver.go#L615-L637) in the
version queue
6. If we're out of versions to try, [backtrack](https://github.com/sdboyer/gps/blob/0.5.0/solver.go#L730) to a
   previous failure and try new versions of that, in hopes it might open new
   possibilities
7. If backtracking fails, then [solving failed](https://github.com/sdboyer/gps/blob/0.5.0/solver.go#L281)

That's not the easiest thing to follow in the abstract, so here's an example. (We're working on replacing this text with a fancy iterative visualization!)

1. Start with dependencies on `A` and `B` in unselected queue
2. Pick `A` to explore; discover that it has tag versions `1.1.0` and `1.1.1` available
3. Attempt atom `A`@`1.1.1`
4. It passes validation; select it, and discover dependency `C` with constraint `=2.0.1`
5. Add `C` to the unselected queue
4. Pick `C` to explore; discover that it has tag versions `2.0.0` and `2.0.1` available
5. Attempt atom `C`@`2.0.1`
6. That atom meets `A`'s constraint, so it passes validation; select it
7. Pick `B` to explore (it's all that's left in the unselected queue); discover that it has tag versions `1.0.0`
8. Attempt atom `B`@`1.0.0`
9. Validation fails: atom has a dependency on `C`@`=2.0.0`, which is disjoint with `A`@`1.1.1`'s dependency on `C`@`=2.0.1`
10. No more versions of `B` to try; begin backtracking
11. `C` was last selected; attempt its next version, `2.0.0`
12. Validation fails: `C`@`2.0.0` also does not meet `A`@`1.1.1`'s requirement of `C`@`=2.0.1`
9. No more versions of `C` to try; backtrack again
10. `A` was last selected; attempts its next version, `1.1.0`
11. Validation succeeds; select it, and discover dependency `C`@`=2.0.0`
12. Add `C` to the unselected queue
10. Pick `C` to explore; it still has `2.0.0` and `2.0.1` available
11. Attempt atom `C`@`2.0.1`
12. Validation fails: `A`@`1.1.0` wants `C`@`=2.0.0`
13. Attempt atom `C`@`2.0.0`
14. Validation succeeds; select `C`@`2.0.0`
15. Pick `B` to explore; it still has just `1.0.0`
16. Attempt atom `B`@`1.0.0`
17. Validation succeeds; `B`@`1.0.0` wants `C`@`=2.0.0`, which is what we have already. Select `B`@`1.0.0`
18. Unselected queue is empty - we found a solution!
    * `A`@`1.1.0`
    * `B`@`1.0.0`
    * `C`@`2.0.0`

The important thing to note here is that this is a tightly-constrained
iterative algorithm: at each step, we're only checking selecting a given atom
would result in a valid overall state *with respect to what we currently know*.
We don't go traipsing off along transitive paths, because we know we'll get
there eventually. For example, we selected `C`@`2.0.1` even though `B` couldn't
have accepted it, because we hadn't looked at `B` yet. This is slightly
wasteful (the real algorithm has some means for minimizing wasted work), but
it's also *fully general*.

There are some crucial aspects of the solver this example overlooks - where all
the dependency information comes from in the first place, how lock data factor
in, initial solver inputs, package-level vs. project-level analysis, and other
non-version types of constraints. Let's tackle each of these in turn.
