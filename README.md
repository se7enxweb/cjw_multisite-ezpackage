# cjw_multisite-ezpackage

The source of **CJW Multisite**, the starter site package of the
[CJW Themes Jumper](https://github.com/se7enxweb/cjw_themes_jumper) design (design `starter`) for Exponential: one
folder per package, unpacked. The setup wizard, the kickstarter and `exp:install` download the built archives
(`.ezpkg`) from the package server,
[exponential.packages.exponential.earth](https://exponential.packages.exponential.earth/exponential/6.0/6.0.15/index.xml);
this repository is where they are made.

The packages are built and tested for **Exponential 6.0.15**.

## What is in it

| Package | Type | What it brings |
|---|---|---|
| `cjw_multisite` | site | The site package: an English and a German site with the administration (`admin`, `editor`). Its installer (`settings/cjw-multi-site-installer.php`, `cjw-starter-install.php` and the settings scripts) writes the siteaccesses, the active extensions, roles and the post-install fixes, and imports the starter content |
| `cjw_multisite_democontent` | contentobject | The starter content in German and English with its content classes, plus side files the installer reads: `cjw-class-additions.xml`, `cjw-explayouts.json` (layouts), `cjw-paths.json` (URL paths) and `cjw-starter-import.json` |

Each folder has a `package.xml` (name, version, dependencies, install items), a `documents/LICENCE` and the files
the package installs.

### What it needs

| Needed | Where it comes from |
|---|---|
| `sevenx_classes`, the base content classes | The package server; its source is [se7enxweb/sevenx-ezpackage](https://github.com/se7enxweb/sevenx-ezpackage) |
| `cjw_multisite_democontent` | This repository |
| The extension `cjw_themes_jumper` in `extension/` | [se7enxweb/cjw_themes_jumper](https://github.com/se7enxweb/cjw_themes_jumper); Exponential 6.0.15 requires it in its `composer.json`. It brings the design and the **images and files** of the starter content (`share/content-images`, `share/content-files`), which are in no package |

Without the extension the install logs the missing files and the site has no design.

## Installing

You do not need this repository to install the site. Choose CJW Multisite in the setup wizard, or install it from
the command line. Most of the starter content is German, so choose German too:

```bash
./console exp:install --package=cjw_multisite --languages=eng-US,ger-DE
```

The help pages of an Exponential installation describe every way: `doc/help/site-packages/cjw-multisite/`.

### Building the site from a site spec

The installer of `cjw_multisite` can build a site from a site spec right after the installation: a JSON file with
a content tree, layouts, the rules that show them and a few site settings (`extension/explayouts_core/doc/SITE_SPEC.md`). It is the last step of the installer
(`postInstallApplySiteSpec`); without a spec it does nothing. No AI provider is needed; an assistant may write the
file, and every spec is checked the same way.

**Without a spec the step does nothing**: no `EXP_SITE_SPEC` and no `[site_spec] File=` means the site is installed
exactly as before. A spec is never applied unless you name one.

The package ships an example, `site-spec/example.json`: an "Example site" folder below the root of the starter
site (`"parent": { "remote_id": "cjw-starter-o-root" }`, so the pages are part of the site and get its URLs) with
a News folder, two articles and an About page, one layout and the rule that shows it on the new folder. The layout
(`example_home`, type `layout_2`) has a title, a rich text block and a list of the latest news in its main zone,
and takes its header and footer from the starter's shared layout `cjw-starter-l-2` ("Starter - C - Header /
Footer") through zone links. Two things a spec of your own for this design needs as well: the design draws only
layouts whose name starts with `Starter - ` (`cjw_jumper.ini [LayoutSettings] LayoutNamePrefixes`), and the
starter site's own rules have priorities up to 1120, so the example's rule has 2000 (the higher priority wins). It
uses only the `folder` and `article` classes of `sevenx_classes` and the standard blocks, so it applies to a fresh
installation. Name it to try the step:

```bash
EXP_SITE_SPEC=site-spec/example.json ./console exp:install --package=cjw_multisite --languages=eng-US,ger-DE --apply
```

A relative path is read from the root of the installation first; when there is no such file there, it is read
from the imported site package, which is where `site-spec/example.json` is. An absolute path is read as it is. To
build your own site, copy the example, change it (the format, every key and the field values per datatype are in
`SITE_SPEC.md`; the JSON Schema is `extension/explayouts_core/share/spec/site-spec-1.schema.json`), check it with
`./console exp:layouts:spec validate <file>` on an installation, and name your file instead.

or in `kickstart.ini` for the kickstarter:

```ini
[site_spec]
# the spec file; a relative path is read from the root of the installation, else from the site package
File=site-spec/example.json
# true (default): content and layouts are published and rules enabled; false: drafts only
Publish=true
# the user the site is built as (default: the administrator of the installation)
#User=admin
# the siteaccess the spec's settings go to (default: the site's user siteaccess)
#Siteaccess=site
```

The variables `EXP_SITE_SPEC_PUBLISH`, `EXP_SITE_SPEC_USER` and `EXP_SITE_SPEC_SITEACCESS` do the same as `Publish`,
`User` and `Siteaccess`. The whole spec is checked before anything is written; an invalid spec is reported in the
setup log and the site stays as installed. Every change is logged in `var/log/site-spec.log`. The same spec can be
applied (or applied again: a second run changes nothing) at any time with `./console exp:layouts:spec apply <file>
--publish`.

### Anonymous install report

The installer of the multisite packages (`settings/install-scripts.php`) reports each install anonymously to
`https://install.exponential.earth/api/v1/telemetry`, so the project can count installs per version and see how many
fail. It prints one line when the install starts. Each install is reported twice under one random run id, so it is
counted once: at its start and with its result (success, or failure when the post-install stops or the run ends
before it). Each report is one request with a two-second timeout; an error is ignored, so the install never waits
long and never fails because of it.

What is sent, and nothing else (`kind` `run`, schema 2 of
[telemetry.schema.json](https://install.exponential.earth/schema/telemetry.schema.json), `channel` `cjw`): the run
id, the Exponential version, PHP major.minor, the database type, whether the install replaces an existing site,
whether it is a test or automation run (`internal`), and the events (`start`, `result.success` or `result.failure`).
No host name, address, path, site name, user name or e-mail is sent, and the receiver keeps no address.

Turn it off with any of:

- the environment variable `EXP_SETUP_TELEMETRY=0` (also `off`, `no`, `false`, `disabled`);
- the environment variable `DO_NOT_TRACK=1`;
- the command line flag `--no-telemetry`;
- `site.ini` `[SetupSettings] Telemetry=disabled`, the setting of the setup wizard's own report.

Automated installs (CI, demo rebuilds, test installs) set `EXP_TELEMETRY_CHANNEL_INTERNAL=1`; their runs are counted
on their own line, never in the public figures. A caller that already reports the install (the Exponential
Installer, the kickstarter) hands its run id over in `EXP_TELEMETRY_RUN`, and the installer reports under that id;
it passes the id and the channel on in `EXP_TELEMETRY_RUN` and `EXP_TELEMETRY_CHANNEL`.

## Building

```bash
cd packages
./build.sh
```

`build.sh` packs every folder of `packages/` into `<folder>.ezpkg` next to it, the same script as in the 7x
package repository. It leaves out version control folders and files (`.git`, `.gitignore`, `.svn` ...), editor and
system leftovers (`.DS_Store`, `.idea`, `*~`, `*.swp`), backup copies (`*.bak`, `*.bak.*`) and `node_modules`. The
built archives are not committed here.

`bin/pack.sh --output-dir=<dir>` does the same into another folder (it also leaves out `.cache`), and
`ant/createzpkg.sh` packs a single folder.

To publish a new build, copy the changed `.ezpkg` files into `exponential/6.0/6.0.15/` of
[se7enxweb/exponential.packages.exponential.earth](https://github.com/se7enxweb/exponential.packages.exponential.earth)
and commit them there. Test a package by importing and installing it in a throwaway installation first.

## Changing a package

- Keep the `md5sum` attributes in `package.xml` equal to the files they name.
- The version of each package is in its `package.xml` (`<number>6.0</number>`, `<release>15-stable</release>`). The
  package server's `index.xml` lists `cjw_multisite` with the same text (`version="6.0-15-stable"`), so the setup
  wizard sees an imported copy as current.
- Commit subjects start with `Added:`, `Updated:`, `Removed:` or `Renamed:`.

## License

GNU General Public License, version 2 or (at your option) any later version. The full text is in
[LICENSE](LICENSE); both packages state the same in their `package.xml` (`<licence>GPL</licence>`) and in
`documents/LICENCE`. The `cjw_themes_jumper` extension, with the starter content's images and files, is under the
GNU GPL version 2 as well.

## Problems and contributions

Report problems in the issues of this repository. Pull requests are welcome; how to submit a site package of your
own to the package server is described in the
[contributing guide of the package server](https://github.com/se7enxweb/exponential.packages.exponential.earth/blob/master/CONTRIBUTING.md).
