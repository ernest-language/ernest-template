# Known issues

What is known to be wrong or missing and not planned, written down so that nothing known goes unsaid: each line a corner a program must be built on purpose to meet, or a fact of the repository's own tests and tools. What a first user meets is not here, since it is fixed when found, or planned.

The lines stand under headings by what meets them, and a new line goes in its family; lines that say one thing are one. A line leaves by its kind. Where the design is silent or promises more than the code does, a sentence of the design states what the code does, the lines of that kind taken in one item. A misleading help or error text is mended, those lines in one item. A defect of the code is taken by the next item that changes that code, whose brief carries its family's lines, as [`agents.md`](agents.md)'s *The brief* says. A defect of Ernest's or of OTP's goes when it is mended there, and a line decided not built stays as the decision. A release reads the lines against the code, as [`release.md`](release.md)'s *The readers* says.

## The template's own tests

- **The template's `make test` passes a path the template has and a copy lacks.** A file a copy takes whole that names the entry module or the launcher by the template's name, `template/`, or another path a copy renames or removes, passes here and is refused at the copy's first `make test`. None names one: `tools/docs.ern` names `template/log.md` as a string, not a backticked path, only to leave it out of the paths it checks, which in a copy leaves nothing out. `template/release.md`'s fourth step runs a copy's first `make test` before each tag, so a copy that takes a tag does not meet it; a copy made from `main` between a push and its tag can.

## What `make release` carries

- **A port program or any other executable under `priv/` is carried with its debug information.** `release` strips each `.so` alone, so a NIF loses its debug information and such a file keeps it. A path of the checkout that such a file names is refused as a NIF's is.
- **A `CC` given on make's command line reaches each Erlang application's make without the map.** Make passes it down over the environment's, so what the application builds may name the checkout's paths, and `release` refuses a path that is left once it has stripped the file.
- **A checkout at a short path, such as `/src` or `/code` in a container, may be refused for a path it does not carry.** `release` refuses a file of the stage's `ebin/` or `priv/` that holds the path's bytes anywhere, and a short path can stand in a file's code or data: `/src` stands in a NIF that names its source `libsodium/src/libsodium/sodium/codecs.c`. A clone at a longer path does not meet it.

## A checkout's path

- **Some target fails where the path of a checkout or of an unpacked archive holds a `'`, a `"`, a backtick or a `$`.** The recipes write the path between quotes, so the shell stops with a syntax error or reads another path. A `PREFIX` or a `DESTDIR` that holds a space, a quote or a backtick stops `make install`, and one that holds a `$` installs under another path.
- **A checkout whose path holds a space cannot build C under `erl/` through `CC`.** The option that keeps the path out of what the compiler writes, `-ffile-prefix-map`, is split at the space. A program with no C builds, tests, releases and installs there.

## A run by hand

- **`make format` under an `ern` before 0.16.0 is not refused, and may lay the modules out in that `ern`'s own layout.** Such an `ern` lays out each module it can read, and ends with an error where it cannot read one. Where the two layouts differ, `make test` under the release `package.conf` names refuses the modules, with the command that lays them out again.

- **A run at a checkout's top without `--libs-dir erl` finds no `priv/` of an Erlang application that looks for it by name alone, where the checkout is not named after the application.** The host takes the root package's directory's name, up to its first `-`, for the application's (report §11.9), so in a clone named `ernest-<name>` the application's on_load fails, and the run faults after the host's warning. Ernest keeps the host's rule, as ernest-language/ernest#143 decided. Every target that runs at the checkout's top passes `--libs-dir erl`. An application of the program's own takes the `priv/` beside its module's `ebin/` where `code:priv_dir` answers `{error, bad_name}`; one the program stands on as a submodule keeps the line until its own repository does.
