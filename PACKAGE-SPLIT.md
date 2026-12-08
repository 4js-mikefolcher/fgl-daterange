# Splitting fgldaterange into two packages

Handoff, written 2026-12-03. Owner of the repository and of the decisions below: Mike Folcher.
Nothing in this plan has been started; it is the work to do.

## Goal

Today one fglpkg package, `fgldaterange`, carries both halves of the date range field: the BDL
library and, under `gbc/`, the GBC widget, which the developer copies by hand from
`.fglpkg/packages/fgldaterange/gbc/` into a GBC customization. After the split, the same
repository produces two packages:

| Package | Tool and registry | Contents | Installed where |
| ------- | ----------------- | -------- | --------------- |
| `fgldaterange` | fglpkg | The BDL library `com.fourjs.fgldaterange.DateRangeHelper` (compiled) and the docs | The Genero application: `fglpkg install fgldaterange` |
| `@fourjs/gbc-daterange` | npm, Artifactory repository `gbc-packages` (`https://fourjs.jfrog.io/artifactory/api/npm/gbc-packages/`) | The widget: the `gbc/` folder | The GBC customization: `npm install @fourjs/gbc-daterange` |

The two halves are installed by different tools in different projects, often by different
people. With npm, the customization records the widget's version in its own `package.json` and
lock file, and `npm update` replaces "copy `gbc/` again and rebuild".

Not changing: one repository for both packages; the layout (the BDL library at the top, `gbc/`
as the npm package's root folder; moving the BDL side into a `bdl/` folder is out of scope); the
widget and helper code; the value exchanged between them.

## Where things stand

- **`main`** (`61ae97d`, after PR #3): `fgldaterange` 0.1.0, with `"files": ["com/**/*.42m", "gbc/**"]` in
  `fglpkg.json`. It has never been published to an fglpkg registry (`fglpkg info fgldaterange`
  finds it in neither `gi` nor `4js-artifactory`), and the repository has no tags. Removing
  `gbc/` from it therefore breaks no installed user.
- **PR #2, branch `npm-package`** (open,
  <https://github.com/4js-mikefolcher/fgl-daterange/pull/2>): turns `gbc/` into the npm package.
  It adds `gbc/package.json`, `index.js`, `README.md` and `LICENSE`, renames the widget template
  to `DateRangeWidget.template.html` (registered by the widget at startup, see "Things that will
  bite"), and fixes three README lines. Version 0.1.0 was published from it to `gbc-packages` on
  2026-11-20. The README inside that published 0.1.0 has wrong install steps; the branch has
  the corrected ones, which need a new version to reach Artifactory.
- **Branch `docs-userguide`**: merged into `main` on 2026-12-08 as PR #3, and deleted. It edited
  `README.md`, `GBC-SETUP.md`, `CHANGELOG.md` and `fglpkg.json` (adds `USERGUIDE.md` to `docs`),
  added `USERGUIDE.md`, and recorded a GBC 6.00.10 run in `README.md` and `TESTING.md`. These are
  the files the split rewrites.
- **Tested so far**, by hand in Chrome against the examples:
  - the npm route on GBC 6.00.09, installed from a local tarball and again from Artifactory
    (13 checks);
  - the npm route on GBC 6.00.10, in a customization installed from Artifactory (15 checks);
  - the copy route on 6.00.09, after the template rename.

  Not tested since the template change: anything on the 6.00.04 tree, the GBC generation without
  jsface and `modulum`.
- **Sibling packages** built the same way, published to the same registry, with the same install
  steps in their READMEs: <https://github.com/4js-mikefolcher/gbc-loading-animations> and
  <https://github.com/4js-mikefolcher/gbc-bdl-events>.

## Order of work

1. Done: `docs-userguide` was merged on 2026-12-08 (PR #3). The split rewrites the same
   sections, so it starts from that `main`.
2. Rebase PR #2 on `main` and merge it. Its README changes are in two places that
   PR #3 did not touch: the paragraph starting "Nothing else: the build picks up
   every `.js`" and the first bullet under "Files".
3. Branch `split-packages` from `main`, make the changes below, open a PR.
4. Release both packages (see "Release").

## Decisions

Already made, do not reopen:

- One repository, two packages, current layout.
- npm name `@fourjs/gbc-daterange`, published to `gbc-packages` on fourjs.jfrog.io.
- jQuery and daterangepicker stay vendored in `gbc/vendor/daterange` (why: "Things that will
  bite").
- The template is `DateRangeWidget.template.html`, registered at runtime.

To confirm with Mike before starting, recommendation first:

1. **A route without npm.** Recommended: keep it as a documented fallback. The same two folders
   still work when copied into a customization, so the source simply changes from the fglpkg
   package to the npm package (`node_modules/@fourjs/gbc-daterange/`, or the tarball from
   `npm pack @fourjs/gbc-daterange`). Alternative: drop it and document npm only.
2. **Versions.** Recommended:
   - **fglpkg `fgldaterange` 0.2.0:** its contents change, and `CHANGELOG.md` already records a
     0.1.0 that contained `gbc/`.
   - **npm `@fourjs/gbc-daterange` 0.1.1:** a README change only.

   From then on the two versions move independently, and each README names the versions of the
   other package that work with it.
3. **Tags.** Two packages in one repository need distinct tags. Recommended: `v<version>` for
   fglpkg (what `fglpkg bump --git` writes) and `gbc-v<version>` for npm.
4. **Changelogs.** Recommended: the root `CHANGELOG.md` for fglpkg (it ships with
   `fglpkg docs`), and a new `gbc/CHANGELOG.md` for npm.
5. **Who can install.**
   - **fglpkg:** which registry `fgldaterange` is published to (`gi` or `4js-artifactory`).
   - **npm:** `gbc-packages` refuses anonymous reads (401). Every customer needs Artifactory
     credentials, unless the repository is opened for anonymous reading.

## The contract between the two packages

Separate versions mean these must stay in step by hand. A change to any of them is a breaking
change for both packages: bump both, record it in both changelogs, and update the compatibility
line in both READMEs.

- **The value:** JSON `{"startDate":"YYYY-MM-DD","endDate":"YYYY-MM-DD"}`, an empty field being
  an empty value. `DateRangeHelper` (`serialize`, `deserialize`) and the widget must agree on it.
- **In a CONSTRUCT:** the criteria text the widget gives the runtime, `start:end` in the field's
  `dateRangeFormat` (`10/21/2026:11/19/2026`). See "Where it works" in `README.md`.
- **The 4ST attributes:**
  - `customWidget=dateRange`, on an EDIT or a LABEL;
  - `dateRangeFormat`, in moment.js tokens; in a CONSTRUCT it must match `DBDATE`;
  - `dateRangePresets`.
- **The field:** an EDIT with `SCROLL`, read into a `STRING`.

## Changes, file by file

### fglpkg side

- **`fglpkg.json`**:
  - **`files`:** `["com/**/*.42m"]`.
  - **`description`:** the BDL helper only, naming `@fourjs/gbc-daterange` as the widget.
  - **`version`:** per decision 2.
  - **`docs`:** keep `README.md`, `USERGUIDE.md`, `GBC-SETUP.md`, `CHANGELOG.md` and `LICENSE`.
    BDL developers read `GBC-SETUP.md` with `fglpkg docs`.
- **`.gitignore`**: add `gbc/node_modules/` and `*.tgz` (the output of `npm pack`).
- **`Makefile`**: in the header, `make gas` now installs the npm package into the test
  customization (see `examples/`). Nothing else changes.
- **`README.md`**:
  - **Introduction:** "fglpkg package `fgldaterange`" becomes the two packages, with the
    compatibility line.
  - **"What is in the package":** becomes "The two packages", a table with package, registry,
    contents and install command. The examples and tests stay in the repository.
  - **"Install":** two steps, `fglpkg install fgldaterange` for the BDL side, then
    [GBC-SETUP.md](GBC-SETUP.md) for the customization. The paragraph about fglpkg hooks not
    being able to install the widget becomes "a GBC customization installs it with npm".
  - **"The GBC widget > Adding it to a customization":** the npm steps, then the copy fallback
    if kept.
  - **"Libraries":** the reason for vendoring changes. It is no longer "no npm step in the
    customization". It is now: the package has no npm dependencies, so a customization keeps a
    single moment.js, and jQuery and daterangepicker stay out of the chunk every application
    loads at startup.
  - **"Developing":** `make check` now lists only `DateRangeHelper.42m` and the docs. Add
    `cd gbc && npm pack --dry-run` for the npm side.
- **`GBC-SETUP.md`**: rewrite around npm, with the same steps as `gbc/README.md`:
  1. the `.npmrc` scope line;
  2. a `package.json` in the customization, then `npm install`;
  3. the import in `js/Packages.js`;
  4. the Sass import;
  5. the build: `npm install` at the GBC root, `npm ci --prefix customization/<name>`,
     `gbc build --vite`;
  6. selecting the customization in the `.xcf`.

  Then "Without npm" for the fallback. The table of fglpkg install locations goes. Keep it and
  `gbc/README.md` word for word the same where they overlap.
- **`USERGUIDE.md`**:
  - **"Set it up once > 2. Add the widget to a GBC customization":** the npm steps.
  - **"The customization holds a copy of the widget":** goes.
  - **"Troubleshooting":**
    - the row "A new version of the package changes nothing in the browser" becomes
      `npm update` in the customization, then rebuild;
    - add a row: the package landed in the GBC project's own `package.json` (the customization
      has none);
    - add a row: a 401 from Artifactory (credentials);
    - add a row: `npm ci` fails at the GBC root (no lock file yet, use `npm install`).
- **`CHANGELOG.md`**: the new fglpkg version. The GBC widget is no longer in the fglpkg package;
  it is the npm package `@fourjs/gbc-daterange`.
- **`TESTING.md`**: the set-up paragraph, where `make gas` now installs the npm package.
- **`CLAUDE.md`**, under "Project-Specific", for the agents that work here, three lines:
  - two packages come from this repository;
  - `gbc/` is an npm package and must stay free of npm dependencies;
  - the template stays `.template.html`.

### npm side (`gbc/`)

- **`gbc/README.md`**:
  - **"Copying the files instead":** take the two folders from the npm package
    (`node_modules/@fourjs/gbc-daterange/`, or an unpacked `npm pack` tarball). The fglpkg
    package no longer ships them.
  - **Add the compatibility line.**
  - **Add a pointer to the BDL side:** `fglpkg install fgldaterange`.
- **`gbc/package.json`**: the version per decision 2; add `"CHANGELOG.md"` to `files` if
  decision 4 adds `gbc/CHANGELOG.md`. Keep the `"sass"` field and the optional `moment` peer
  dependency as they are.
- **`gbc/CHANGELOG.md`**, new:
  - 0.1.0, 2026-11-20: first npm release;
  - the new version.
- **The widget code:** no change expected.

### `examples/`

- **`examples/Makefile`, target `gbc`**: install the npm package instead of copying `../gbc/js`
  and `../gbc/vendor`, so that `make gas` tests what customers install. Roughly, as shell (in
  the Makefile recipe `$dest` is written `$$dest`, as the current target does):

  ```sh
  npm pack ../gbc --pack-destination "$(CURDIR)/$(BIN)"         # bin/fourjs-gbc-daterange-<v>.tgz
  cp -R "$(GBCPROJECT)/customization/sample" "$dest"
  printf '{ "name": "%s", "private": true }\n' "$(GBCNAME)" > "$dest/package.json"   # before npm install
  (cd "$dest" && npm install --no-audit --no-fund "$(CURDIR)/$(BIN)/fourjs-gbc-daterange-<v>.tgz")
  printf 'import "@fourjs/gbc-daterange";\n' > "$dest/js/Packages.js"
  printf '\n@import "@fourjs/gbc-daterange";\n' >> "$dest/sass/customization.scss"
  ```

  **Install the tarball, not the folder.** `npm install ../gbc` makes a symlink, which has not
  been tried with GBC's Vite build: the `?raw` and `?url` imports and the `"sass"` field would
  resolve through a path outside the GBC project. The tarball route is the tested one.

  Update the header comments of `examples/Makefile` and the "Examples" section of `README.md`.
  The target already needs Node for `gbc`; it now runs `npm` too. GBC 6.00.10 asks for Node
  22.13 or later.

### Not changing

`com/fourjs/fgldaterange/`, `tests/`, the BDL code, forms and styles of `examples/`, and
`gbc/js/` and `gbc/vendor/`.

## Verification before the PR

- **BDL side:**
  - `make && make test`: 23 fglunit tests.
  - `make examples`.
  - `make uitest`: 28 functional tests through GGC; needs Java and a GGC.
- **fglpkg contents:** `make check`. The pack list holds
  `com/fourjs/fgldaterange/DateRangeHelper.42m` and the docs, and nothing under `gbc/`.
- **npm contents:** `cd gbc && npm pack --dry-run`. Today that is 15 files:
  - `index.js`;
  - the six files of `js/daterange/`;
  - the five of `vendor/daterange/`;
  - `README.md`, `LICENSE` and `package.json`;
  - plus `CHANGELOG.md` if added.
- **In a browser:**
  - `make gas GBCPROJECT=<a GBC 6.00.09 or 6.00.10 project>`, then `make gas-stop`.
  - The same with `GBCPROJECT=<the 6.00.04 tree>` and another `GASPORT`.
  - Each build must finish without warnings. Walk sections A to F of `TESTING.md` on both.

  The 6.00.04 run is the one that matters. The runtime template registration has never run on
  that generation. It should work: `registerRawTemplate` exists in its `TemplateService.ts` and
  its `init()` adds to the template table without clearing it. But nobody has checked.
- **The copy fallback,** if kept: unpack the tarball, copy the two folders into a fresh
  customization, add `@import "../js/daterange/DateRangeWidget";`, build, and open one screen.
- **No stale docs:** this should find nothing outside this file and the changelogs:

  ```sh
  git grep -n -e 'packages/fgldaterange/gbc' -e 'gbc/\*\*' -e 'Copy `gbc/` again' -e 'npm ci` at'
  ```

## Release

fglpkg, with a Genero 6 `fglcomp` on `PATH`, because `fglpkg pack` labels the package with the
Genero major it finds:

```sh
make check
fglpkg publish --dry-run
fglpkg publish            # add --registry 4js-artifactory if that is decision 5
git tag -a v0.2.0 -m "fgldaterange 0.2.0" && git push origin v0.2.0
```

On the Genero Intelligence registry a new version waits for an admin's approval and cannot be
changed once approved.

npm, with Artifactory credentials in `~/.npmrc`:

```sh
cd gbc
npm pack --dry-run
npm publish               # publishConfig sends it to gbc-packages
git tag -a gbc-v0.1.1 -m "@fourjs/gbc-daterange 0.1.1" && git push origin gbc-v0.1.1
```

Treat a published npm version as final too: publish a new version rather than replace one.

Afterwards, a customization that already uses the package (`^0.1.0`) picks up 0.1.1 with
`npm update`, for example `customization/purple` in Mike's GBC 6.00.10 project.

## Things that will bite

All of these came up while building and testing the npm package.

- **A customization without a `package.json`.** npm looks up the directory tree for the nearest
  `package.json`. In a customization folder without one, `npm install @fourjs/gbc-daterange`
  installs into the GBC project and adds the package to GBC's own `package.json`. Create the
  customization's `package.json` first.
- **No lock file in GBC.** GBC ships no `package-lock.json`, so the first install at a GBC root
  is `npm install`; `npm ci` refuses to run without a lock file.
- **`gbc-packages` is a local repository.** It does not proxy npmjs (`npm view moment` gives a
  404 there). Map only the scope, with `@fourjs:registry=...` in the customization's `.npmrc`;
  never make it the default registry, or GBC's own install fails. Credentials go in each
  user's `~/.npmrc`, never in the customization.
- **Vite only.** The legacy `gbc build` (without `--vite`) pastes the customization's files into
  one script. The widget's `import` and `export` statements break it, and GBC does not load.
- **Templates in `node_modules` are not found.** The build collects `*.tpl.html` from GBC's
  `src/js/base` and the customization's own `js/` only. Hence `DateRangeWidget.template.html`,
  imported with `?raw` and registered with `TemplateService.registerRawTemplate` at startup.
  Do not rename it back to `.tpl.html`: in the copy route the build would register it as well,
  and `registerRawTemplate` refuses a second template with the same id (it logs an error and the
  first one stays). `registerRawTemplate` is public in GBC's source but not documented in the
  GBC manual.
- **No npm dependencies in `gbc/`.**
  - moment.js is an optional peer dependency, so the widget uses the copy GBC already has.
  - A dependency on daterangepicker or moment would install a second moment.js in the
    customization, which the widget's `import "moment"` would find first.
  - The build's `manualChunks` rule puts every module from `node_modules` into the `third-party`
    chunk that every application loads at startup.
  - That is why jQuery and daterangepicker are vendored and imported with `?url`: Vite copies
    them to `assets/`, and the widget downloads them the first time a form shows an editable
    date range field.
- **The `"sass"` field.** `@import "@fourjs/gbc-daterange";` in a customization's stylesheet
  works because of the `"sass"` field in `gbc/package.json`. Keep it.
