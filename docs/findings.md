# Findings

The full review of commit `760436e`, 2026-12-27: K, C and D, and no S, since the template takes no input from another party. Each line ends in its verdict. **Fix** gives the fix's shape, and **Drop** the reason. **Q** follows the user's decision of that number. Each reader's whole list stands below the lines.

- **Q1, decided: a narrower promise.** `make release` carries `lib/` and what is built under `erl/` as they stand, the pages say so, and an archive to publish is made in a fresh clone of the tag.
- **Q2, decided: milestone and MVP alone.** The history check holds neither a step nor an item with its number.
- **Q3, decided: one sentence on older releases of `ern`.** `make format` under an `ern` before 0.16.0 becomes a known issue.

## K, the cold reader

- K1: a tracked link leads the archive out of the checkout. **Fix**. `test`, `release` and `install` refuse a link git tracks.
- K2, D3: `.gitignore` names no `erl/*/ebin/`. **Fix**. It does.
- K3, D2: a package's license is dropped. **Fix**. The archive and the installation carry it.
- K4: a library cannot quote a call of itself. **Fix**. A part may stand in a doc block.
- K5: a copy is made from `main`, and its log names the newest tag. **Fix**. The log names the newest tag of that day, and a release takes what changed since it.
- K6: a plain Makefile compiles again under `sudo make install`. **Fix**. The README's step says to compile only what is newer.
- K7: a release passes with no section of `CHANGES.md`. **Drop**. The note is a step of `docs/release.md`.
- K8: a library installed from its archive holds the documents too. **Drop**. Ernest's `ern install` copies them (§11.9), and `docs/build.md` says what each way enters.
- K9: which known issues are the template's own. **Fix**. A section of that name holds them.
- K10: step 2's rule on `test/`. **Fix**. The sentence goes, since both places say "where it exists".
- K11: how a program takes a library. **Fix**. Step 1 says what a library's README holds.
- K12: `0.0.0` beside `-dev`. **Drop**. `0.0.0` names no release, as *VERSION carries -dev between releases* decided.
- K13, D13: too much on older releases of `ern`. **Fix**, by Q3.
- K14: the paragraph on a NIF speaks to a library alone. **Fix**. An application's README has its form, and the sentence for one processor its place.
- K15, D14: small things in the steps. **Fix**.
- K16: sentences read twice. **Fix**.

## C, the code reader

- C1: an archive's members are its maker's. **Fix**. They are root's, and writable by their owner alone.
- C2, D1: a release carries what stands under `lib/`. **Fix**, by Q1.
- C3: a document whose name has a space is dropped without a word. **Fix**. The name is refused. Beside it stands a name that runs as a command, found when this line was tried, which the same line refuses.
- C4: a release carries Erlang that git does not hold. **Fix**, by Q1, and `docs/build.md` says when a module leaves the top `ebin/`.
- C5: the history check misses common forms. **Fix**.
- C6: it refuses ordinary words. **Fix**, by Q2. A date stays refused.
- C7: `.gitignore` hides modules under `src/`. **Fix**. Each build directory is named by its place.
- C8: a checkout at a path with a space. **Fix**, and two known issues for what is left.
- C9: the checker's own git refuses another user's checkout. **Fix**.
- C10, D4: a mask of 077. **Fix**. What is staged and installed is made readable.
- C11: anchors where a heading holds markup. **Fix**.
- C12, D6: an `.ern` file deeper under `examples/`. **Fix**. It is a module, built and not run.
- C13: the checker's tests miss half of its breaks. **Fix**. A test runs the checker over a small repository.
- C14: the command check stops at `env`, `./` and a tab. **Fix**.
- C15: `make -j run`. **Fix**. What `RUN_NEEDS` names is made once the program is built.
- C16: `install` removes another program's documents. **Fix**. It refuses them.
- C17: a launcher that is not executable makes a library. **Fix**. It is refused.
- C18: a `## ` line in a code block of `CHANGES.md`. **Fix**.
- C19: forms of a citation passed over. **Fix**.
- C20: shorter code. **Fix**, where it comes out shorter.
- C21: names. **Fix** the checker's. **Drop** the Makefile's: a comment above each says what it refuses.
- C22: a refusal no section states. **Fix**.
- C23: a byte-order mark. **Fix**.

## D, the documents reader

- D5: a known issue names a step a copy removes. **Fix**.
- D7: the reason for running the examples first. **Fix**. It goes.
- D8, D9: false sentences of `template/design.md`. **Fix**.
- D10: `since` in a new module. **Fix**.
- D11, D12: two lines of `docs/known_issues.md`. **Fix**.
- D15: `make lib` builds what `ERL_DEPS` names. **Fix**.
- D16: §11.1 for §11.2. **Fix**.
- D17: lists in two places. **Fix** the three that had parted. **Drop** the rest: `CLAUDE.md` says where a fact goes, and `docs/README.md` what each page is.
- D18: what only `template/design.md` says and a copy needs. **Fix**. `docs/build.md` says what `deploy/` is, and `docs/writing.md` how the log is split.
- D19, D20, D21: a sentence, the order of `docs/release.md`'s steps, and a long list. **Fix**.

## K's list

K, cold reader of `README.md`, the module pages and `CHANGES.md`, at 760436e. Everything was read, built and tried in `<scratch>`; nothing in `<checkout>` was edited or built, and nothing left the machine. Line numbers are `README.md`'s unless another file is named.

#### A hole someone could use against a release

**K1. `make release` follows a tracked symbolic link out of the checkout and publishes what it reaches.** This is usable against any program made from the template: a merged pull request that adds one link (a one-line diff, mode 120000) puts the releaser's files in the next public archive.
- Place: line 25-27, "`make release` ... and every file it carries committed". The printed recipe is `tar chf - ... | tar xf - -C stage/...`.
- Shown in the application copy (`app/clones/rec`):
  - `ln -s $K/outside-secret.txt examples/notes.txt`, commit, `make release`: exit 0, and `tar xzOf build/word_count-0.2.0.tar.gz word_count-0.2.0/examples/notes.txt` printed `outside the checkout`.
  - `ln -s ../../../../outside-dir examples/data`, commit, `make release`: exit 0, and the archive lists `examples/data/sub/id` and `examples/data/.hidden`. A link to a directory carries the whole tree, dot files included, so a link such as `examples/data -> ../../../.ssh` would carry a key directory.
- I tried only `examples/`. `make install` from a checkout reads through links too: with a dangling link it stopped at `cp: cannot stat 'examples/data'`.
- Fix: `make release`, and `install` from a checkout, refuse a tracked link whose target resolves outside the checkout or to a file git does not track.

#### Defects

**K2. Step 4 says `.gitignore` names the program's own `ebin/`, and it does not.**
- Place: line 77, "a `Makefile` whose default target compiles them into its `ebin/`, which `.gitignore` names". `.gitignore` names only `/ebin/` and `/priv/` at the top.
- Shown in the library `tally` with `erl/tally/`: after `make`, step 6's own `git add -A` staged `A  erl/tally/ebin/tally_native.beam`. In a clone with the template's `.gitignore` unchanged, `git status` shows `?? erl/tally/ebin/` after every build. `make test` and `make release` pass either way.
- Fix: `.gitignore` gains `/erl/*/ebin/`, or the sentence says the author adds the line.

**K3. An application's archive and installation carry a named package without its license.**
- Place: line 59 and step 4, "`THIRD_PARTY_LICENSES` appears with the first borrowed file".
- Shown: `word_count` names `tally 0.2.0`. `lib/tally/LICENSE` stands in the checkout. `word_count-0.1.0.tar.gz` carries `lib/tally/{build,ebin,priv,src,VERSION,package.conf}` and no `LICENSE`; so does `PREFIX/lib/word_count/lib/tally/`. The same holds of a submodule's `.beam` (`ebin/shout.beam`).
- Nothing tells the author that a package or a submodule counts as a "borrowed file".
- Fix: the archive and the installation carry each package's `LICENSE*` and notices, or step 4 says a package and a submodule go in `THIRD_PARTY_LICENSES`.

**K4. A library cannot show a call of itself in the README as an `ernest` block.**
- Place: line 7, "a few lines quoted from the program's own source".
- Shown: I quoted the two lines of `Tally.words`'s doc example. `make test` answered `README.md:8: a part of an Ernest block stands in no tracked module`. The same lines with `/// ` before each pass; the function's definition passes; the bare call does not.
- The message names neither the part nor what would be taken.
- Fix: the checker finds a part among a doc example's lines without their `/// `, or line 7 says what a library quotes.

**K5. Step 3 has the log name a tag the copy was not made from.**
- Place: line 74, "`docs/log.md`'s first entry names the template's tag, the newest under *Tags*". Line 63 makes the copy from `main`'s head.
- Shown: `git describe --tags 760436e` gives `v0.16.9-3-g760436e`. `v0.16.9`'s `package.conf` says `"ernest": "0.16.0"`, and the copy's says `0.17.0`. A copy made today writes "begun at its tag `v0.16.9`", which is untrue, and a later refresh "over the tag the log last names" starts from the wrong base.
- Fix: line 63 begins from the newest tag (`git clone --branch v<tag>`), or the entry names the commit.

**K6. A plain Makefile for the program's own Erlang breaks the `sudo` paragraph's promise.**
- Place: line 13, "so that nothing in the checkout is compiled again and its files stay yours"; line 77 asks only for "a `Makefile` whose default target compiles them into its `ebin/`".
- Shown without sudo: with `all: mkdir -p ebin; erlc -o ebin src/*.erl`, `make`, then `make install PREFIX=...` rewrote `erl/shout/ebin/shout.beam` (`find . -newer marker`). Under `sudo` that file would be root's. The plain template writes nothing in the checkout at `make install`.
- Fix: step 4 gives the rule (compile a `.beam` only where its source is newer), or `install` does not run an application's make where its `ebin/` stands built.

**K7. `make release` makes an archive whose `CHANGES.md` has no section for the version.**
- Place: line 53, "`CHANGES.md` says what each release changes"; `CHANGES.md`, "Between releases the next release's section stands first".
- Shown: `tally` 0.1.0 and 0.2.0 and `word_count` 0.1.0 and 0.2.0 were released with `CHANGES.md` as the template has it. A `## 0.3.0, unreleased` heading at `VERSION` 0.2.0 also passes `make test`.
- No step of the last section opens the first section. I did not read `docs/release.md`, which may cover it by a step.
- Fix: `make release` refuses where the first heading is not `VERSION`'s, and step 4 opens `## 0.1.0, unreleased`.

**K8. A library's `make install` enters different files from a checkout and from its archive.**
- Place: step 1's line, "enters the library, its manual pages and its license notices".
- Shown: from the checkout the installed `lib/tally` holds `LICENSE package.conf VERSION src build` (plus `ebin priv`). From the unpacked archive (`ern install .`) it also holds `README.md`, `CHANGES.md` and `Makefile`.
- Fix: the archive route stages as the checkout route does.

#### Clarity

**K9. Step 6 does not say which lines of `docs/known_issues.md` are the template's own** (line 91). The file has five lines under three headings, and four describe the Makefile every copy takes whole. I guessed the first heading alone. Fix: name the heading.

**K10. Step 2's rule on `test/` is odd beside the text it edits** (line 73). Both places are already conditional ("where they exist", "where it exists"), `make test` passes with them left in, and `examples/` gets no such rule. I left them in and nothing objected. Fix: drop the sentence, or treat `examples/` alike and say why.

**K11. A library's README has no place that says how a program takes it.** I wanted the `package.conf` entry (name, version, URL, and the digest `make release` writes beside the archive) and found it only in Ernest's guide. A library entered by `make install` is not found by any program that has a `package.conf`, which is every application of the template: `no module Tally ...; tally 0.1.0 is installed, and a package reads only what package.conf names`. Fix: step 1 gives a library a short section with the entry, and its `make install` line says who can then use it.

**K12. `VERSION` before the first release contradicts line 39.** Line 39 says a checkout between releases carries `-dev`; step 4 says "`VERSION` stays `0.0.0` until the first release sets it". At `0.0.0` `make release` made `name-0.0.0.tar.gz` and `word_count-0.0.0.tar.gz` without a word. At `0.1.0-dev` and `0.2.0-dev` the refusal and the install were as line 39 says. Fix: a copy begins at `0.1.0-dev`, or `make release` refuses `0.0.0`.

**K13. Lines 35, 37 and 49 spend six sentences on `ern`s far below the floor, and one claim did not show.**
- Under 0.14.2 and 0.15.0 `make format` exited 0 and wrote nothing, so "`make test` then fails its check of the layout" did not happen; it holds only where the layouts differ.
- Under 0.12.0 and 0.13.0 it failed on `tools/docs.ern` as the paragraph says.
- The two sentences on an `ern` before 0.11.0 I could not try: none is installed.
- Fix: keep line 35's first sentence and cut the rest.

**K14. The NIF paragraph speaks to a library alone** (line 81). An application's archive carries `ebin/` and `priv/` the same way and no `erl/` (verified for `ebin/shout.beam`), so it is as bound to its machine. I built no NIF. Also "in a sentence before the last" puts the new sentence between "a checkout of the release's tag serves that machine" and "There `make install`...", which breaks "There". Fix: say "a program", and place the sentence by quoting its neighbor.

**K15. Small things in the steps.**
- Line 65: "Replace `NAME` and `<name>` with it in `CLAUDE.md`": `CLAUDE.md` holds no `<name>`.
- Line 5: "the repository an Ernest application is begun from", though it serves a library too, and "application" elsewhere means an Erlang one.
- Line 7: I guessed what "Then where to begin." asks for, and that the last sentence stays in a copy.
- An application keeps "or a library's root module" and "A library's archive carries..."; a library keeps "the entry module, or". No step cuts them.

**K16. Sentences I read twice.**
- Line 65: "This file's `NAME`, its title and its license's line, is the name a user writes, and its first sentence writes it so: ...".
- Line 49: "An installed program runs under the `ern` that built it ...". I first took it that the launcher remembers its `ern`; with none on `PATH` it says `cannot run ern: put ern on PATH, or name it with ERN=`.
- Line 39: "`make install` there enters the build under that version. `make release` refuses it, since a `package.conf` can name a release alone."
- Line 43: "`--libs-dir erl` puts each application's `ebin` on the load path ...": an option with no job named.
- Line 77: "Only the application of the program's name, a submodule or the program's own, carries a `priv/`: another is a package of its own."
- Line 74: "... the newest under *Tags* on its GitHub page, which the files `CLAUDE.md` calls the template's are refreshed from."

#### Ernest's, not the template's

- **`List.each` draws no help.** `List.forEach(names, report)` written as `List.each(names, report)` gave `[unknown-name] unknown name List.each` and nothing more. Ask: a help naming `List.forEach`.
- **Every test is named twice**, as a binding and as a string: `let saysAMissingFile = Test.Case(name = "says a missing file", run = fn() = ...)`. Seven sites in my two programs, one in the template's `src/name.ern`, 57 in the checker by `ern test`'s count. `ern format` lays a `run` that is a `match` 22 columns in.
- **Moving an entry to a new version takes a removal by hand** of what `ern unpack` itself wrote: `the entry for tally says 0.2.0, and lib/tally holds 0.1.0; remove it, and ern unpack puts 0.2.0 there`. The template's `make clean` stands in for it.
- **No job builds a program's own Erlang.** Each `foreign fn` of the program's own costs a hand-written Makefile, an ignore line and an `ERL_DEPS` entry (two sites, `tally` and `shout`); K2 and K6 come from there.
- **`ern install dir` copies every regular file at the top** (report §11.9), which is what makes K8.
- No message of `ern`'s left me guessing. The refusals of an older `ern`, a missing archive, an empty submodule and an installed package no manifest names were each clear at first reading.

#### What I read and ran, and what I did not get to

**Read:** `README.md` whole; `CHANGES.md`; the module pages and manual pages `make doc` wrote for the template, the application and the library; and, where a step sent me to edit, `docs/design.md`, `docs/plan.md`, `docs/log.md`, `docs/known_issues.md`, `LICENSE`, `SECURITY.md`, `.github/ISSUE_TEMPLATE/`, `assets/README.md`, `.gitignore`, the Makefile's variables and the launcher. Of Ernest: `report/toolchain.md` whole, `guide/style.md` whole, parts of `report/library.md`, `report/language.md` and `guide/language.md`, and `examples/wc.ern`. I also ran `git tag`, `describe` and `show` in the main checkout, reading only.

**Ran:**
- Every target of *Building* in the clone and in an unpacked archive, with install and uninstall under private prefixes, with and without foreign files there.
- The claims on `ERN` (absolute and relative, no `ern` on `PATH`), on older `ern`s (0.12.0 to 0.16.1), on git missing, on uncommitted and untracked files, and on `--config-dir`.
- The application `word_count` by the last section: two modules, a `test/` end-to-end test, an example, a package entry for `tally`, and a submodule under `erl/`. I cloned it with and without `--recursive`, released it at 0.0.0, 0.1.0 and 0.2.0, tried `0.1.0-dev`, and installed it from its archives.
- The library `tally` by the last section: released at 0.1.0 and 0.2.0, with an Erlang application of its own and a `priv/` at 0.2.0, and tried at `0.2.0-dev`. Programs of my own used it from its archive under `lib/` and from my own copy of the installation. I also ran its tests in a clone named `ernest-tally`, where the `priv/` fallback of step 4 held.

**Not reached:**
- Any `sudo` run, and the default `/usr/local`.
- An `ern` before 0.11.0, and a development build of `ern` for `make release`'s refusal.
- A NIF, and `strip`.
- The GitHub steps. I only read them, and could have followed each: *Use this template*, the *Tags* page, private vulnerability reporting, the social preview.
- New pictures under `assets/`; I kept the template's.
- `deploy/`.
- A library's `make install` into an installation closed to writing, which I did not risk on the shared one.

## C's list

C, the code reader, on 760436e6. Everything below was run under ern 0.17.0 in `<scratch>`, unless a finding says otherwise. `make test` on the clean clone passes, with 57 checker cases.

#### Usable against a released program

**C1. Files root unpacks from an archive belong to a stranger.** `Makefile:566`, `tar -czf build/$(NAME)-$(VERSION).tar.gz -C stage …`.
- The archive records the builder's own user and group, and the write bits of his umask. `tar tvzf … --numeric-owner` prints `-rwxrwxr-x 1000/1001 … chart-0.2.0/bin/chart`.
- Tar run by root keeps both. Under `fakeroot` with umask 022, every file came out owned by 1000 and writable by group 1001, the launcher and `build/chart.erc` among them. I had no real root to try it with.
- The README's *Running* has the program run from an unpacked release. Where root unpacked it, the local user numbered 1000 can rewrite what others, root among them, then run. The archive also publishes the builder's account name.
- Fix: add `--owner=0 --group=0 --numeric-owner --mode=go-w` to that `tar`.

#### Defects

**C2. `make release` ships whatever stands under `lib/`, not what `package.conf` pins.** `Makefile:348-358`, `packages = for dir in lib/*/`. README: "every file it carries committed".
- **A linked package.** I linked `lib/leaf` to a checkout at `VERSION` `0.1.0-dev` with an uncommitted edit, against an entry for 0.1.0 with a digest. Release exits 0, and the archive holds `lib/leaf/VERSION` = `0.1.0-dev` and the edited source.
- **A dropped package.** With `"packages": []` and an old `lib/leaf` left behind, release exits 0 and still ships `lib/leaf/`.
- `make test` (line 260) names such leftovers in the dependent too. A dropped package that no longer compiles fails `make test`, while `make` passes.
- Fix: release refuses a directory under `lib/` that `package.conf` does not name, that is a link, or whose `VERSION` is not the entry's. It should stage each package from its checked archive. The dependent should read only the named packages.

**C3. `make release` exits 0 with a document missing, and some file names break it or `make install`.** `Makefile:544`, `tar chf - … | tar xf -`, and `DOCS`, lines 115-121.
- With `assets/my shot.png` tracked, release prints `tar: assets/my: Cannot stat … Exiting with failure status`, then writes the archive without the picture and exits 0. The pipe drops the first tar's status.
- `make install` with that file, or with `deploy/café.md`, ends in `find: 'deploy/caf\\303\\251.md': No such file or directory`, status 2, with the program already half installed. `git ls-files` quotes names past ASCII, and the shell splits at spaces. `make test` passes in both cases.
- Line 640, a library's install, has the same pipe.
- Fix: tar to a file and then unpack it, so that a failure counts. Read the names with `-z`, or have `make test` refuse a document's name with a space or past ASCII.

**C4. `make release` ships Erlang that git does not hold.** `Makefile:525`: `ls-files --others` asks about `src` and the documents, never `erl/`.
- An untracked `erl/sound/src/sound_extra.erl` shows as `??` in `git status`. Release exits 0 with `ebin/sound_extra.beam` in the archive. An untracked source inside a submodule does the same. A modified tracked file is refused.
- After the source is deleted, `erl/sound/ebin/sound_extra.beam` stays, and both the top `ebin/` and the next archive still carry it. So `docs/build.md`'s "A module removed under `erl/` is gone from the top at the next `make lib`", and `Makefile:159-160`, do not hold for an application whose Makefile only compiles, as README step 4 describes.
- Fix: ask `ls-files --others --exclude-standard` in `erl/` and in each submodule, and build `erl/` from an emptied `ebin/` for a release.

**C5. The history check misses the commonest forms.** `tools/docs.ern:1225`, `outerPunctuation`. The opening comment says each word is read "without the punctuation around it", but only `( ) , ; : . *`, the backtick and `"` come off, and only at a word's ends.
- These pass with status 0:
  - in `src/`, `Io.println("Milestone 3 brings the windows")`, since the word read is `Io.println("Milestone`;
  - in the README, `[Milestone 3](x)`;
  - in `CHANGES.md`, `[Begun from the template](docs/log.md#begun-from-the-template)`, `[2026-11-07](x)` and `docs/plan.md#m2`;
  - in a comment, `finding C7?`, `[2026-11-07]` and `Milestone [2]`.
- Fix: split at every character but letters, digits, `-`, `_`, `/`, `.` and `'`, and cut a `#anchor` before `namesFile`.

**C6. The same check refuses ordinary program text, with no way out.** `tools/docs.ern:1139-1148`. A test named `"shows item 2"`, a comment `Each step 10 ms long`, one naming the host's epoch `2001-01-01`, and a README's `as step 2 says` are each refused (`the line names an item`, and so on). A program about recipes, orders or wizards meets this at once. Fix: hold `src/` code and the README to milestone and MVP alone, or to `item`/`step` only beside the word plan.

**C7. `.gitignore` silently hides modules.** Lines 2, 6 and 9: `build/`, `lib/` and `stage/` have no leading slash. With `src/leaf/stage/deck.ern` and `src/leaf/lib/deck.ern`, `git add -A` and `git status` say nothing and `make test` passes, so the pushed repository lacks them. Only `make release` names them, and `git add` then refuses them as ignored. Fix: `/lib/`, `/stage/`, `/build/`, `/tools/build/`, `/test/build/`, `/examples/build/`.

**C8. A checkout at a path with a space builds, but cannot be tested, released or installed.** `Makefile:106`, `safe.directory=$(CURDIR)` unquoted.
- It prints `git: 'ace/proj' is not a git command … git did not answer`. Quoting the setting mended all three when I tried it.
- A path with `(` or `'` stops with a bare shell syntax error.
- By reading only: line 171's `-ffile-prefix-map=$(CURDIR)` splits at a space too.
- Fix: quote it, and refuse in words a path that cannot be served.

**C9. The checker lacks the ownership setting the Makefile passes.** `tools/docs.ern:299`. In a checkout another user owns, as root in a container has, `listed` passes and everything builds. The last step then ends with `docs: git ls-files failed` and no reason. I simulated this with git's `GIT_TEST_ASSUME_DIFFERENT_OWNER=1`. Fix: pass `-c safe.directory=` there too, and print git's standard error.

**C10. A checkout made under umask 077 installs wrongly.** `copy`, `Makefile:325`, and lines 639-641.
- An application's install leaves the launcher `-rwx------` and `build/name.erc` `-rw-------`, even when it is run under umask 022. After `sudo make install`, no one but root could run it.
- A library's install fails: `ern install: stage/leaf-0.1.0/src may not be read and entered by every user`.
- Fix: `chmod -R u+rwX,go+rX,go-w` on what is staged and installed.

**C11. The log's anchors are not GitHub's where a heading holds markup.** `slugOf`, `tools/docs.ern:1404`. The opening comment says "An anchor is GitHub's".
- For `## The _x_ rule` the checker demands `#the-_x_-rule` and refuses `#the-x-rule`. The same goes for a heading with a link, an entity, or closing `#`s. The test at line 2473 pins the wrong answer.
- That GitHub drops the markup is from my memory of its documentation. I made no request.
- Fix: slug `Markdown.text` of the heading block's inlines, which gave `x a a_b _c` for `## _x_ [a](b) … ##`.

**C12. "What else stands under it is data, not built" is false for `.ern` files.** `Makefile:99`, `docs/build.md` *The examples*. A broken `examples/data/sample.ern` fails both `make examples` and `make test`, since `ern build … examples` and `ern format` walk the tree. Fix: say that an `.ern` in a directory under `examples/` is a module, built and laid out but not run.

**C13. Most of the checker can be broken with `make test` green.** I made 108 single breaks. 64 leave the module's 57 tests green, and 58 of those leave the checker's run over the template green too. Among the 58:
- any one of the six checks removed from `main`, or `main` ignoring long paragraphs;
- `findUncited` with either half removed. `untested` has no test at all: inverted, only the run over the template catches it;
- `linksTo` ignoring the anchor, or the title;
- code spans inside emphasis, strong emphasis or a link no longer read;
- `bin/` launchers no longer read as commands, `test/` or `examples/` dropped from `isProgram`, and `]`, `'` and curly quotes dropped from the closing marks.

The Makefile and the launcher have no test. Fix: one test that runs the built checker over a small temporary repository holding one break per rule and compares its whole output.

**C14. The command check passes the README's own form.** `isCommand`, `tools/docs.ern:796-807`. `sudo env PATH="$PATH" make install   into /usr/local` passes, because `env` stops the reading. So do `make test<TAB>the layout` and `./bin/p x  the program`. Fix: read past `env` and a leading `./`, and count a tab as two spaces.

**C15. `make -j run` starts `RUN_NEEDS` before the program is built.** `Makefile:303`, `run: all $(RUN_NEEDS)`. A target that needs `build/chart.erc` passes under `make run` and fails under `make -j4 run`. `docs/build.md` promises "builds the program and then each target". Fix: run them by `$(MAKE)` inside the recipe.

**C16. `make install` deletes another program's documents.** `Makefile:664`, `rm -rf $(TREE) $(DOC_DIR)`. A `share/doc/name/OTHER` standing before a first install is gone after it, with no refusal, though a foreign launcher is refused. Fix: refuse a `share/doc/NAME` where no `lib/NAME` stands.

**C17. An application whose launcher lost its execute bit is taken for a library.** `Makefile:131`, `test -x bin/$(NAME)`. With `core.fileMode=false`, `make release` exits 0 without the launcher, and `make install` enters the application into Ernest's own installation. The checker asks something else, whether git tracks a file under `bin/`. Fix: test `-e`, and refuse a launcher that is not executable.

**C18. A `## ` line inside a code block of `CHANGES.md` ends the release section.** `isNoteHeading`, `tools/docs.ern:1108`. A path that names nothing after such a block passes with status 0, and is named once the block is gone. Fix: use `headingsOf`, as every other check does.

#### Clarity

**C19. Citations written slightly otherwise are skipped silently.** `tools/docs.ern:989`. With no section 9 in the design, `Design §9`, `design's §9`, `design: §9`, `"design §9"` and `design §2 and §9` all pass. A test's comment that opens `// Design §1:` is told `§1 has no test naming it`. Fix: read `bare(word)` in either case, and name an unread `§n` near the word.

**C20. Code that could be shorter.**
- `sentencesFrom`, line 672: the double reverse is `List.reverse(char :: acc) <> List.map(marks, charOf)`. I ran both forms, and they are equal.
- Line 299: `-c core.quotePath=false` does nothing beside `-z`.
- `List(#(Int, String))` at 11 signatures means an index from 0 in some and a line number from 1 in others, with `index + 1` at three places. Use `numberedFrom(1, lines)` throughout.

**C21. Names.**
- In the Makefile, `listed`, `privs`, `carried` and `prefixed` are refusals named as if they were values. `refuse_unlisted` and the like would say so.
- In the checker, `listed` (line 997) answers the citations after a word, and `findUncited` also finds citations of no section.

**C22. A refusal no section states.** `Makefile:650`: install refuses where `build/NAME.erc` is absent. Neither `docs/build.md` nor the recipe's comment says so.

**C23. A byte-order mark.** `Markdown.parse` now passes over one, and `headingOf` does not. A design whose first line is a mark and `## 1. One` gives `design §1 is no section`. Otherwise I found the checker's comments in agreement with 0.17.0's `Markdown`. Fix: drop the mark in `fileText`.

#### Ernest's

1. **A hole takes only a name or a field.** The checker writes one shape of line two ways: seven `let place = placeOf(...)` that exist only to fill a hole, and four `placeOf(...) <> "…"`. `"\{place("a", 1)}x"` is refused as `malformed-hole`.
2. **No function ends a program with a line on standard error.** `Io.printlnError(cause); Os.exit(1)` stands at three sites.
3. **No function strips a prefix or suffix "if there".** `Option.withDefault(String.stripPrefix(x, p), x)`, or its suffix form, stands at three sites.
4. **`Markdown.located` does not say whether a block stands in a quote or a list, or how a heading was written.** The checker rereads the source line with a pattern for it (`headingOf`, `lineAt`).
5. **A refusal without its remedy.** `ern run: …/mdocs.erc is not at the path of its namespace Docs` does not say to name the file `docs.erc`. Report §0 asks that a refusal name what to write.

#### What I read and ran

**Read whole:** the Makefile, the launcher, `tools/docs.ern`, `src/name.ern`, `package.conf`, `VERSION`, `.gitignore`, `.github/`, `README.md`, `docs/build.md`, `docs/design.md`, `docs/release.md`, `docs/README.md`, `docs/known_issues.md`, `template/design.md`. **Of Ernest's:** §0, §2.2, most of §11.9, §11.7, §11.8, E.0, E.5, the style guide, most of G.2, and the 0.17.0 notes in part.

**Ran:**
- copies of an application and of libraries: with a package, with their own Erlang and a NIF, with a submodule, with `test/`, with `examples/`, and with a log split by day;
- release, unpacking and install from both, into a prefix and into my own copy of the installation;
- `ERN=` by a relative path, `-j`, CR LF files and odd paths.

What I tried there and do not list worked.

**Not reached:** a real root or `sudo`, macOS, another `ern` or OTP release, a node by `--config-dir`, packages that depend on packages, `erl/` applications with Elixir-style module names, and an install cut short midway.

I edited nothing in `<checkout>` or in the shared installation.

## D's list

D, the documents reader, on commit 760436e62ac5e8cb5340d85c3e5900cf53d8bac5, with ern 0.17.0.

I found nothing that someone could use against a released version of a program.

In what follows, "app" is a copy taken through the README as an application, `probe`. "Library" is a copy taken through it as a library, `gizmo`, later with a NIF under `erl/gizmo/`. Both were built and tried.

### Defects

**D1. `make release` carries what stands under `lib/` as it stands, and two pages say it cannot.**
- Places: `docs/build.md:43`, "or a file it carries that git does not track, ignored or not"; `README.md:26-27`, "every file it carries committed".
- In app I edited `lib/gizmo/src/gizmo.ern` by hand and added a package `lib/stray` that `package.conf` does not name. `make release` succeeded. The archive held the edited source (`int * 222`) and `probe-0.0.0/lib/stray/src/stray.ern`.
- The Makefile's own comment (479-482) lists the narrower truth: `src/`, the documents, `package.conf`, `VERSION`, the Makefile, the launcher, the top `ebin/` and `priv/`.
- Fix: have `release` refuse or freshly unpack `lib/`, or say in both places that `lib/` is carried unchecked.

**D2. An application's archive and installation drop the license of each package they carry, and no page tells the author.**
- Places: `docs/build.md:51`, "and nothing else of it"; `README.md:59`, "Third-party code, where there is any, is listed with its licenses in `THIRD_PARTY_LICENSES`"; `README.md:77`, "appears with the first borrowed file".
- `lib/gizmo` holds `LICENSE` after `ern unpack`. The archive's `lib/gizmo/` holds only `build ebin priv src VERSION package.conf`. The `packages` recipe that `make install` uses copies the same parts.
- `ern install` keeps a package's notices (§11.9). `template/design.md:49` names an application under `erl/` as borrowed, and never a package.
- Fix: carry each package's `LICENSE` and `THIRD_PARTY_LICENSES`, or say in README step 4 that a package under `lib/` enters `THIRD_PARTY_LICENSES`.

**D3. `.gitignore` does not name the `ebin/` the README says it names.**
- Place: `README.md:77`, "compiles them into its `ebin/`, which `.gitignore` names".
- `.gitignore:13-14` holds `/ebin/` and `/priv/`, the top ones alone. In library, `git add -A -n`, the command of the README's last step, printed `add 'erl/gizmo/ebin/gizmo.beam'` and `add 'erl/gizmo/priv/gizmo_nif.so'`.
- Fix: "which the copy adds to `.gitignore`, with a `priv/` the build makes", or add `erl/*/ebin/` to `.gitignore`.

**D4. A library's `make install` fails under a umask of 077, and nothing says so.**
- Places: `docs/build.md:69`; the cause is the stage at `Makefile:639-644`.
- `(umask 077; make install)` printed `ern install: stage/gizmo-1.0.0/src may not be read and entered by every user`, one such line for each file, and `Error 1`. A fresh clone under that umask failed the same way.
- Fix: stage under `umask 022`.

**D5. A line that every copy keeps points at a section every copy removes.**
- Place: `docs/known_issues.md:19`, "as the README's step 4 has it". Step 4 goes with *Beginning from the template*.
- Fix: state the fallback in the line, or in `docs/build.md`, and point there.

**D6. What stands deeper under `examples/` is not data where it ends in `.ern`.**
- Places: `docs/build.md:27`, "what else stands under it is data"; the comment at `Makefile:99`, "not built".
- `examples/data/helper.ern` was compiled to `examples/build/data/helper.erc`. A data file `examples/data/input.ern` that is no module failed `make examples` with `[unexpected-token]`. `make format` and the layout check walk it too.
- Fix: "every `.ern` under it is compiled, and one at its top is run".

**D7. The reason given for running the examples before the document check is false.**
- Places: `docs/build.md:27`, "since a document may name what an example wrote"; `Makefile:210`.
- The checker reads what git tracks, not the disk. With both files on disk, `README.md` naming `examples/build/show.erc` was refused (`names nothing`). `build/examples/absent`, which does not exist, passed.
- Fix: drop the reason.

**D8. `template/design.md:22` is stale against the report.**
- "the report states that of a named package alone (§11.9)", of finding `priv/` beside `ebin/`.
- §11.2 now says it of any application: "The host finds an application's `priv` beside its `ebin`, and so too beside a directory named `ebin` that `--load-path` names". §11.9 says it of the root package's own `ebin` too.
- Fix: cite §11.2 and drop the clause.

**D9. Five more false sentences in `template/design.md`.**
- Line 15, "Everything the template does, the toolchain does already": no `ern` job writes an archive, strips, lays out Erlang or installs an application (`ern --help`).
- Line 18, "No job touches the network": a node does, `ern run --config-dir` (§8.7). Fix: "Neither job reads the network".
- Lines 29 and 95 say `template/` holds the note and the log. It also holds `release.md`, as `README.md:88` says.
- Line 45, "`known_issues.md` holds the lines of the checker": its one line on the checker is the template's own, which a copy removes.
- Line 77, "in the order it runs them": see D20.

**D10. `docs/release.md:23` asks for more `since` lines than Appendix E.0 does.**
- "every exported declaration that appeared since the last release ending its doc block with its own `since`", with an exception for the first release alone.
- E.0 rule 6 gives a declaration its module's `since` unless its own is later. So a module new in a later release needs one line, not one for each declaration.
- Fix: "and in a new module, the module's doc block alone".

**D11. `docs/known_issues.md:14` overstates what a `CC` on the command line causes.**
- "what the application builds names the checkout's paths, and `release` refuses them".
- With the C compiled by a relative path, `make release CC=gcc` succeeded, since `strip -S` took the paths out. With an absolute source path and an `assert`, it was refused.
- Fix: "and `release` refuses a path that is left after the strip".

**D12. `docs/known_issues.md:5` contradicts `docs/release.md:17`.**
- "A release reads every line against the code"; the other says "at a patch only the lines whose code the patch changed".
- Fix: drop "every line" and keep the pointer.

**D13. `README.md:37`, "and `make test` then fails its check of the layout", holds only where the two layouts differ.**
- `ERN=<0.15.0> make format` on the template changed nothing, and `make test` under 0.17.0 passed.
- Fix: "and where that layout differs, `make test` fails".

**D14. `README.md:65`, "Replace `NAME` and `<name>` with it in `CLAUDE.md`".** `CLAUDE.md` holds no `<name>`; `NAME` stands on lines 1 and 3 alone. Fix: drop "and `<name>`".

**D15. `README.md:17` and `:41` say `make lib` builds "each Erlang application under `erl/`".**
- It builds those `ERL_DEPS` names, as `docs/build.md:15` says. An `erl/other` whose Makefile fails, not named there, was passed over without a word.
- Fix: "each Erlang application `ERL_DEPS` names". The Makefile's head, line 23, says the same wrong thing.

**D16. `docs/build.md:65` cites the wrong section.** "under another, it builds them again … (§11.2)": the rule that recompiles is §11.1's. §11.2 has the refusal to run, which line 73 cites rightly.

**D17. Lists that live in two places.**
- `CLAUDE.md:20-28` and `docs/README.md:5-17` both describe the design, plan, log, `CHANGES.md`, known issues, language feedback, findings and proposals. They have drifted: only `CLAUDE.md` knows `docs/log/`. Fix: one owns the descriptions, and the other points.
- `docs/build.md:57` lists what "stays in the repository" and leaves out `docs/README.md`, `SECURITY.md`, `known_issues.md`, `language_feedback.md` and the proposals. None was in the archives I made. Fix: "every other document stays".
- The form of the next release's section stands in `CHANGES.md:3` and in `docs/release.md:22`. Fix: `CHANGES.md` keeps the pointer.

**D18. Facts a copy needs that only `template/design.md` owns, which a copy removes.**
- What `deploy/` is (line 49). `docs/build.md:57` and `docs/full_review.md:28` use the word, and no page left in a copy defines it.
- How the log is split (line 47): that `docs/log/README.md` keeps what stood above the entries, and each day's heading. Past 256 KB the checker says only "split the log by day under docs/log/". The comment in `tools/docs.ern` holds the index's form and neither of those two.
- Fix: move both to `docs/README.md` or `docs/build.md`.

### Clarity

**D19. `docs/agents.md:26`**, "What goes to an agent is `CLAUDE.md`'s *The work*, which has a session read this file …, and that its report is a claim is its *Honest reports*." I read it three times. Fix: two sentences, "`CLAUDE.md`'s *The work* says what goes to an agent. Its *Honest reports* says that a report is a claim."

**D20. `docs/release.md`'s steps are not in the order they run.** Step 5, the round, runs after step 6 and after the first half of step 7. Its own parenthesis says so. Step 7's first sentence is 117 words and holds the version, the `since` lines, the tag, the key and the archive. Fix: number the round after the release commit, and cut step 7 into a list.

**D21. `docs/build.md:43`** lists the refusals of `release` in one sentence of 102 words. Fix: a list, in the order they are tested.

### Ernest's, not the template's

1. **`ern install dir` refuses modes it could set, and does not say what to do.** Under umask 077 it writes `may not be read by every user` for each file and names no remedy. Yet §11.9 says the job itself makes what it writes readable "whatever the host's mask", and `ern unpack` sets modes itself. Ask: set the modes, or name the `chmod`.
2. **A message I had to read twice.** A module doc block with `# Examples` gives ``[shallow-heading] a heading of level 1 in the module's doc block, which the page's title is``. The "which" reads as the doc block. Its help line is clear. Appendix E.0 rule 6, which asks for the section `Examples`, does not give the level; §11.4 does.
3. **No job makes a package's archive.** The guide (`guide/language.md`, *A release*) sends a package with Erlang or C to this template's `make release`. That costs the Makefile about 149 lines of recipe, comments aside, between lines 319 and 569.
4. **A directory build cannot leave a subdirectory out**, but by a leading dot or by the name `lib` beside a `package.conf` (§11.1, §11.9). That is the cause of D6.

### What I read and ran

**Read:**
- Every document of my area whole, with the Makefile, the launcher, `src/name.ern`, `package.conf` and `.gitignore`.
- `tools/docs.ern` to line 1330 of 2498.
- In the installation: §0, §8.7 in part, §11 to §11.2 in most part, §11.4, §11.6 to §11.9, §12.3, Appendix E.0, `guide/style.md`, the package section of the guide, the README, and the 0.17.0 notes in part. I looked up each section the documents cite, but not every one in full: §4.2, §8.3, §8.4 and E.24 only by heading or search. D8 and D16 are the citations I found wrong.

**Ran, all in my own clones:**
- `make test` on the template, and the README's first and last steps as an application and as a library, each then through `make test`, `release`, `install` and `uninstall`.
- `make`, `run`, `examples`, `clean` and `install` in an unpacked archive.
- A library with a NIF, and an application that depends on it by its archive.
- Most of the launcher's refusals; the refusals of `lib` over `ERL_PRIV`; and those of `release` for `-dev`, a development `ern`, an untracked source and a missing `tools/`.
- `make` or single jobs under the installed erns from 0.12.0 to 0.16.1. I only ran those installations and changed none.

**Not reached:**
- Any run as root or under `sudo`; submodules and the refusal of an empty one; the refusal of another application's `priv/`; the dependent's failing cases.
- The claims on an `ern` before 0.11.0, which is not installed here.
- What GitHub or ernest-lang.org shows, and the `file` and `objdump` steps of `docs/release.md`.
- What `template/design.md` says of Ernest's own `CLAUDE.md` and pages, which the installation does not hold.

The template's checkout is untouched, and nothing left the machine.
