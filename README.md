# NAME

*The Importance of Being Ernest, a Trivial Comedy for Serious People*

> This is `ernest-template`, the repository an Ernest program is begun from, an application or a library. *Beginning from the template*, the last section, says how, and its last step removes this line.

What the program is, in a sentence a stranger can read, and what it does. Then one showing, before *Building*: a picture, a session, or a few lines quoted from the program's own source, a doc block's example among them. Then the one or two links a reader follows next. Nothing here argues what the program's documents argue. This repository was begun from [`ernest-template`](https://github.com/ernest-language/ernest-template), whose last section says how.

## Building

It needs [Ernest](https://ernest-lang.org) on your `PATH`: the release this repository's `package.conf` names, or a later one with the same major number. A release of Ernest with a higher major number may refuse the program or change what it does. Before you use one, wait for a release of the program written for it. `ERN=path/to/ern make` names another `ern`, and its directory stands first on `PATH` for everything the build starts. In a checkout, `make test`, `make install`, `make format` and `make release` need git too, and `make release` needs `sha256sum`. A repository with a submodule under `erl/` is cloned with `--recursive`.

Where only root may write, as under `/usr/local`, run `make` as yourself first, then `sudo env PATH="$PATH" make install`, so that nothing in the checkout is compiled again and its files stay yours. Run `make uninstall` as `sudo env PATH="$PATH" make uninstall`. `env PATH="$PATH"` gives root your `ern` and `erl`, which its own `PATH` may lack. Where you built with `ERN=path/to/ern`, each `sudo` line ends with the same `ERN=path/to/ern`.

```
make            # builds: lib/ filled, each package and then the program compiled
make lib        # lib/ filled by ern unpack, and each Erlang application ERL_DEPS names built by its
                # own make
make test       # in a checkout: the check of the layout, every module's tests, test/ and the examples
                # where they exist, a build of a program that depends on this one, with a run of it
                # where ERL_DEPS names an application, and the check of the documents
make examples   # each program of examples/ built and run, what it writes under build/examples/
make run        # runs the program through its launcher with the arguments RUN_ARGS names
make doc        # the module pages under build/doc/, and the manual pages under build/man/man3/
make format     # lays every module out, as make test checks
make release    # in a checkout: make test, then the archive, build/<name>-<version>.tar.gz, and its
                # checksum beside it; needs an ern from a release, not a development build, and every
                # change committed
make install    # builds, then installs under PREFIX, /usr/local by default, from a
                # checkout or an unpacked archive: make install PREFIX=/home/me/opt/local;
                # DESTDIR=dir stages the installation under dir, for a packager
make uninstall  # removes from PREFIX what make install put there, then share/doc, share,
                # lib and bin under it, each where it is empty, and nothing else; it is
                # given the PREFIX and the DESTDIR the install was given
make clean      # removes what the build wrote, and leaves the archives under lib/
```

Each target that builds the program stops under an `ern` older than the release `package.conf` names, with a line that names both releases.

In a checkout between releases, `VERSION` names the release the checkout works toward, with `-dev` after it, `0.3.0-dev`. `make install` there installs the build as that version. `make release` refuses there, since another program's `package.conf` can name only a release.

`make release` carries the packages under `lib/` and what is built under `erl/` as they stand. It does not check that each package there is one `package.conf` names, or that git tracks each source under `erl/`. An archive to publish is therefore made in a fresh clone.

A package the program loads is an entry of `package.conf`, its name, version, URL and digest, as the report's §11.9 says. `make lib` runs `ern unpack`, which unpacks each package from its archive under `lib/`, `lib/<package>-<version>.tar.gz`, and says which archive to download where one is not there. It then builds each Erlang application the Makefile's `ERL_DEPS` names, with that application's own `make`. `make` builds each package before the program.

Everything the program loads beyond the standard library and Ernest's own libraries is a package under `lib/` or an Erlang application under `erl/`. In a checkout that holds `erl/`, the tests and the launcher, where there is one, run `ern` with `--libs-dir erl`, which puts each application's `ebin` on the load path. `make examples` runs each program of `examples/` with one argument, the path it writes. That path is `build/examples/<program>` followed by the Makefile's `EXAMPLE_SUFFIX`.

`make doc` writes the module pages, CommonMark, under `build/doc/`, and the manual pages, roff, under `build/man/`, where `man -M build/man Ernest.<Module>` shows a module's page. A library's archive carries the module pages under `docs/modules/` and the manual pages under `docs/man/man3/`, which `man -M docs/man` reads in the unpacked archive. `make clean` also removes each package `ern unpack` wrote beside its archive, and leaves a package linked under `lib/` by hand and what each Erlang application built.

## Running

`bin/<name> [--config-dir dir] [argument]...` runs the program from the checkout and from an unpacked release alike, with the packages its `package.conf` names on the load path, and its Erlang. It runs the `ern` on `PATH`, or the one `ERN` names. Once `make install` has put it under a prefix, the installed `<name>` runs the same way, by its path or by a link to it, with the packages under its own `lib/`. An installed program runs only under the `ern` that built it. After a change of `ern`, run `make install` again from the program's archive, which builds the program for the new one. `--config-dir dir` makes the run a node, as *Running Ernest*, the deployment guide of the installation, says; everything else goes to the program.

## The documents

`src/<name>.ern` is the entry module, or a library's root module, and [`docs/design.md`](docs/design.md) the program's design; in the repository, `docs/README.md` says what each other document is. [`CHANGES.md`](CHANGES.md) says what each release changes, and what a user of the release before must change.

The tests live in the modules they test, which `make test` runs. `test/`, where it exists, holds tests run end to end, modules of tests that run the program with the checkout as their working directory, and `make test` runs them too. `tools/` holds the checker of the documents, which `make test` runs last.

Report a security hole privately, through the *Security* tab of [the repository](https://github.com/ernest-language/ernest-template), *Report a vulnerability*, and not in an issue.

## License

NAME is released under the Zero-Clause BSD license, 0BSD, the terms in [`LICENSE`](LICENSE). Third-party code, where there is any, is listed with its licenses in `THIRD_PARTY_LICENSES`.

## Beginning from the template

`template/design.md` says why the template is as it is, and `template/log.md` how it came to be. Make a repository from the template, *Use this template* on GitHub, or a clone with its `.git` removed and `git init` run in it, and then:

1. Set the Makefile's `NAME` to the program's name, one lowercase word or words joined by `_`. Replace `NAME` in `CLAUDE.md` and `<name>` in this file with it, and rename `bin/name` and `src/name.ern` to it. Replace `NAME` in this file, in its title and in its license's line, with the name a user writes: a library's namespace, `Http`, or an application's command. An application cuts what *Building* and *The documents* say of a library alone, and a library what they say of an application or a launcher. A library has no launcher, and removes `bin/name`, *Running* and the `make run` line. It writes its `make install` and `make uninstall` lines so:

   ```
   make install    # builds, then enters the library, its manual pages and its license notices
                   # into the installation of the ern that runs, by ern install
   make uninstall  # takes the library and its pages out of that installation, by ern uninstall
   ```

   Before *Building* it says how a program takes it: the entry of the program's `package.conf`, with the archive's URL. The README stands in the archive and cannot hold the archive's digest, so the entry says where to read it, in the file published beside the archive: `"sha256": "<the 64 hexadecimal digits of <name>-<version>.tar.gz.sha256>"`. It says too that a program with a `package.conf` does not find a library that `make install` entered into the installation.

2. Write `src/<name>.ern`, the module `Name`, with its first test: a program's `main` is its entry point, and a library's module exports what it offers. Every module stands at `src/<name>.ern` or under `src/<name>/`, so that the archive can be a dependency, as `docs/build.md` says. A test cites the design's section it holds in the comment above it, `// design §1: …`, and every section is cited.
3. Say what the program does above and in `docs/design.md`, and begin `docs/plan.md`. `docs/log.md`'s first entry names the template's newest tag on the day the copy is begun, the newest under *Tags* on its GitHub page. A release of the program takes what the template changed since that tag, as `docs/release.md` says.
4. Set `LICENSE`, 0BSD as the template has it, with its year and holder, or another, with the README's sentence to match. Set the entries of `package.conf` and the Makefile's `ERL_DEPS` and `ERL_PRIV` as the program needs them, and where `ERL_PRIV` names anything, *Building* says that `make release` needs `sha256sum` and `strip`. `VERSION` stays `0.0.0` until the first release sets it.

   An Erlang application the program stands on is a submodule under `erl/` of the application's name, read-only and pinned, never a copy. The archive carries its compiled code, so `THIRD_PARTY_LICENSES` appears with the first such application, or with another borrowed file, and `ACKNOWLEDGMENTS.md` with the first name. A package under `lib/` is carried with its own license and notices.

   The program's own Erlang, a module its `foreign fn`s name, is the application of the program's name, `erl/<name>/`, tracked with the program. It holds its modules under `src/`, and a `Makefile` whose default target compiles them into its `ebin/`, which `.gitignore` names. The target compiles a module only where its source is newer, so that `sudo make install` writes nothing in the checkout. No `.app` file is needed. Each recipe line begins with a tab:

   ```
   .PHONY: all clean

   all: $(patsubst src/%.erl,ebin/%.beam,$(wildcard src/*.erl))

   ebin/%.beam: src/%.erl
   	mkdir -p ebin
   	erlc -o ebin $<

   clean:
   	rm -rf ebin
   ```

   After a source is deleted, `make -C erl/<name> clean` removes what it was compiled to.

   What the `Makefile` builds into its `priv/`, the copy adds to `.gitignore`. `ERL_DEPS` names the application as it names any other. Only the application of the program's name may hold a `priv/`. Another application that needs one becomes a package of its own. The archive carries what `ERL_PRIV` names of that `priv/`, `.` for all of it.

   The host names the root package's application after its directory, up to the first `-` (report §11.9), so a clone named `ernest-<name>` holds the application `ernest`. An application of the program's own that finds its `priv/` by `code:priv_dir` takes, where that answers `{error, bad_name}`, the `priv/` beside its module's `ebin/`: `filename:join([filename:dirname(filename:dirname(code:which(?MODULE))), "priv"])`.

   Where `ERL_PRIV` names a NIF, an application's *Building* writes the first sentence of the paragraph below, and then that on another machine, where the C builds, `make install` from a checkout of the release's tag builds the NIF there. A library writes the paragraph whole after the entry its README gives, its facts filled in. The clause on libraries stands only where the NIF links more than the C library. The clause `with <instructions>` and the sentence on `<processor>` without them stand only where the C is compiled for an instruction set beyond the processor's base, as SSE3 on x86-64. Where the C builds on one processor alone, a sentence says so: The C builds on `<processor>` alone, so `<name>` runs on no other processor. It stands before an application's sentence on another machine, or before a library's that begins *Where the C builds*.

   > The archive's NIF loads on `<system>` on `<processor>` with `<instructions>`, with `<C library>` `<version>` or later and `<libraries>`, on Debian and Ubuntu the packages `<packages>`. Neither `ern unpack` nor `ern install` checks the machine. On `<processor>` without `<instructions>`, the NIF loads, and the node ends when the NIF first runs an instruction of `<instructions>`. On any other machine, `ern unpack`, `ern build` and `ern install` succeed without a word. When the program runs, the host warns that the NIF did not load, and the first call that reaches the C faults. Where the C builds, a checkout of the release's tag serves that machine. There `make install` enters the library into the installation, or `make release` writes an archive for that machine, which a program names in its `package.conf` by that archive's own digest.
5. Turn on private vulnerability reporting in the repository's settings, where `SECURITY.md` sends a reporter. Name the repository in *The documents* above and in `.github/ISSUE_TEMPLATE/config.yml`, which send a security hole there too.
6. Remove what is the template's own:

   - this section, and the quoted line under the epigraph;
   - `template/`, the template's design note, log and tag steps;
   - its issue form, `.github/ISSUE_TEMPLATE/rule.yml`;
   - its `findings.md` and `language_feedback.md` under `docs/`, where they stand;
   - the section *The template's own tests* of `docs/known_issues.md`.

   Replace the two pictures under `assets/` with the program's own, and upload its social preview in the repository's settings. Then `git add -A` and `make test`, which reads the files git tracks; until this section and `template/` are gone, it names the paths the first step renamed.
