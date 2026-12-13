# Language feedback

What writing Ernest felt against the principles, a line each, carried to Ernest as `CLAUDE.md`'s *The work* says. Each says where it was found, by the review's finding or the work that met it.

- **§2.2 does not say what of a `///` line is its doc block's text**, met building the template's sentence check, issue #35, with `ern 0.14.0`. A doc block is consecutive `///` lines read as CommonMark, and whether the space after `///` is taken out decides whether four spaces after it begin an indented code block. `ern doc` takes `///` and one space, which only its output shows; §11.6 measures a doc line "with the `/// ` before it" and says no more. A checker of doc blocks guesses (principle 1). The ask: §2.2 states that a doc block's text is each line after its `///` and the one space that follows it, where one does.
