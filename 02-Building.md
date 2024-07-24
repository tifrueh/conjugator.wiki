If none of the provided installation options are feasible for you, you can
always compile Conjugator from source. The `meson` build system makes this quite
easy.

## Prerequisites

To be able to build Conjugator, you'll need the following pieces of software.

### Buildtime dependencies

- A C++ compiler (e.g.
  [clang](https://clang.llvm.org)/[gcc](https://gcc.gnu.org))
- The [meson build system](https://mesonbuild.com/Quick-guide.html)
- [GNU gettext](https://www.gnu.org/software/gettext/gettext.html)

### Runtime dependencies

- The [wxWidgets](https://wxwidgets.org) GUI library

## Getting the code ready

To get the code to your machine, you have a few different options. Which one is
best depends on your usecase.

### Using a release archive (recommended)

If you want a stable release version, it's probably best if you download the
archive from your resired release from the [releases
page](https://github.com/tifrueh/conjugator/releases).

### Building off source control

If you want all the latest (somewhat) stable features, you might consider
cloning the git repository directly and building off of that.

```console
$ git clone https://github.com/tifrueh/conjugator
$ cd conjugator
```

There are multiple branches you can choose from:

- *main*: Should be quite close to a release or pre-release most of the time, but
  there are exceptions.

- *development*: This is where most of the development work happens. Only build
  from this branch if you want to contribute to the development of Conjugator or
  if you want to see where development is going at this current point in time.
  This branch is *highly* unstable.

## Building the app

The build process of the `meson` build system is quite simple. If you want a
simple build that works on your machine, navigate your terminal application to
the directory containing the project and execute the following command:

```console
$ meson setup build
```

This will now generate a build directory called `build`. You can, of course,
give it another name if you so desire.

Next, `cd` into the `build` directory and execute:

```console
$ meson compile
```

And that's it. There should now be an executable file `conjugator` in your build
directory.

### Configuration options

If you want to alter the build in some way, you can either do that with
`meson`'s [builtin options](https://mesonbuild.com/Builtin-options.html), or
with the custom options provided by the Conjugator project. These custom options
are as follows.

| Option            | Possible values           | Default   | Description                                   |
| ----------------- | ------------------------- | --------- | --------------------------------------------- |
| macos_min         | macOS versions, as number | 11        | The minimum macOS version supported           |
| macos_universal   | true / false              | false     | Whether to build a universal binary on macOS  |
| static_wxwidgets  | auto / enabled            | auto      | Whether to statically link wxWidgets          |

*Note: The options beginning with `macos_` are only available on macOS.*

### Alternative targets on macOS

There are three additional build targets for macOS:

| Target        | Description                                                       |
| ------------- | ----------------------------------------------------------------- |
| bundle_mac    | Build a .app bundle in the build directory                        |
| package_mac   | Build a .pkg package in the dist/macos directory                  |
| dmg_mac       | Build a .dmg image containing the app in the dist/macos directory |

### Codesigning on macOS

To enable codesigning on macOS, set the environment variable `CODESIGN` to `1`
when building either the `package_mac` or `dmg_mac` custom build target.

There are two additional environment variables, which can be used to control the
codesigning process:

| Variable  | Default       | Description                                                               |
| ----------| ------------- | ------------------------------------------------------------------------- |
| CERT_PKG  | "Installer"   | The signing identity to pass to `codesign` when signing the .pkg package  |
| CERT_APPL | "Application" | The signing identity to pass to `codesign` when signing the bundle        |

### A note on Windows

While it is probably possible to compile Conjugator using a native Windows
toolchain like Visual Studio, it has never been attempted by any member of this
project. Using something like [MSYS2](https://www.msys2.org) is recommended.

### Creating a Windows installer

The compilation process will generate a file by the name of `conjugator.iss`,
located under `configuration-files` in the build directory. This file can be
used in conjunction with [InnoSetup](https://jrsoftware.org/isinfo.php) on
Windows to create an installer executable. Simply select this file when opening
InnoSetup and then hit compile.

## Installing the app

The process of correctly installing the built application varies across
operating systems.

### Linux (UNIX-based OS's in general)

To install the app on a UNIX-based operating system such as Ubuntu or Arch
Linux, you can use the following command while `cd`-ed into the build directory:

```console
$ meson install
```

*Note: Choosing an installation prefix other than the default `/usr/local` needs
to be done during the configuration step.*

If you want to check what and where to `meson` will install before doing it, you
can use the `--dry-run` / `-n` option:

```
$ meson install -n
```

### macOS

Installation on macOS can either be done the [same
way](#linux-unix-based-oss-in-general), or you can use either the .pkg or .dmg
installer, which you can both build as [alternative build
targets](#alternative-targets-on-macos).

### Windows

On Windows, the installation procedure depends on another piece of software,
InnoSetup, which can be used to compile an installation executable, as outlined
[here](#creating-a-windows-installer). This installer can then be used to
install Conjugator on Windows.
