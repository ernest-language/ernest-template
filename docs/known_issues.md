# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads every line against the code, as [`release.md`](release.md)'s *The readers* says.

## The repository's own tests and tools

- **`tools/docs.ern` reads a table directly under a paragraph's line as the paragraph's text.** Ernest's `Markdown` begins a table only after a blank line or another block (report Appendix G.2), where GitHub draws one, so the table's words count toward the paragraph's 150 and, on a first reader's page, its last sentence's 35, and a path in it is reported at the paragraph's first line.
- **`tools/docs.ern` reads a module's doc blocks by its lines, not by Ernest's tokens.** A line of a `/* ... */` comment between two `///` runs reads as code and ends the block, where Ernest joins the runs. A `///` or `//!` line inside a block comment, or inside a string that spans lines, is read as a doc line.
- **The template's `make test` passes a path the template has and a copy lacks.** A file a copy takes whole that names the entry module or the launcher by the template's name, `template/`, or another path a copy renames or removes, passes here and is refused at the copy's first `make test`. None names one: `tools/docs.ern` names `template/log.md` as a string, not a backticked path, only to leave it out of the paths it checks, which in a copy leaves nothing out. `template/release.md`'s fourth step runs a copy's first `make test` before each tag, so a copy that takes a tag does not meet it; a copy made from `main` between a push and its tag can.
- **An Erlang module whose name Erlang quotes, such as `Foo`, fails `make test` at the dependent's build.** The dependent's module names each module of the program's Erlang in a `foreign fn`, and no `foreign fn` can name one whose atom Erlang quotes, a gap of Ernest's (`language_feedback.md`, ernest-language/ernest#119).

## What `make release` carries

- **A port program or any other executable under `priv/` is carried with its debug information.** `release` strips each `.so` alone, so a NIF loses its debug information and such a file keeps it. A path of the checkout that such a file names is refused as a NIF's is.
- **A `CC` given on make's command line reaches each Erlang application's make without the map.** Make passes it down over the environment's, so what the application builds names the checkout's paths, and `release` refuses them.
- **A checkout at a path short enough to stand in a compiled file by chance, such as `/b`, is refused for a path it does not carry.** `release` refuses a file of the stage's `ebin/` or `priv/` that holds the path's bytes anywhere, and a short path can stand in a file's code or data.

## A run by hand

- **A run at a checkout's top without `--libs-dir erl` finds no `priv/` of an Erlang application that looks for it by name alone, where the checkout is not named after the application.** The host takes the root package's directory's name, up to its first `-`, for the application's (report §11.9), so in a clone named `ernest-<name>` the application's on_load fails, and the run faults after the host's reports. Every target that runs at the checkout's top passes `--libs-dir erl`. An application of the program's own falls back to the `priv/` beside its beam, as the README's step 4 has it; one the program stands on as a submodule keeps the line until its own repository does.
