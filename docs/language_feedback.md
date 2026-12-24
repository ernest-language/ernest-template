# Language feedback

What writing Ernest felt against the principles, a line each, carried to Ernest as `CLAUDE.md`'s *The work* says. Each says where it was found, by the review's finding or the work that met it.

- **A package has no version for a build between releases**, which the README's *Building* states: "In a checkout between releases, `VERSION` still names the last release." Found by ernest-epx's release 0.7.0 review, the template's issue #63, and carried as ernest-language/ernest#140.
- **A `foreign fn` whose module's name holds a control character ends `ern build` in an internal error**, `ctrl_chars_in_module_name` with status 70, where §8.4 takes Erlang's escapes between an atom's quotes. Found reading the template's known issue on an Erlang module whose name holds a line feed, and carried as ernest-language/ernest#141.
- **Ernest's library has no reader of a module's doc blocks**, so `tools/docs.ern` reads them by lines with a reader of §2.2 of its own, which parts from Ernest's at a block comment between two `///` runs, as `docs/known_issues.md` says. Raised by ernest-http, and carried as ernest-language/ernest#144.
- **`Markdown` reads a table directly under a paragraph's line as the paragraph's text, where GitHub draws a table**, a departure Appendix G.2 states, which `tools/docs.ern` meets as `docs/known_issues.md` says. Raised by ernest-http, filed on the user's word, and carried as ernest-language/ernest#145.
