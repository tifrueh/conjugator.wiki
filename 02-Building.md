If none of the provided installation options are feasible for you, you can
always compile Conjugateur from source. The `meson` build system makes this
quite easy.

## Prerequisites

To be able to build Conjugateur, you'll need the following pieces of software.

### Buildtime Dependencies

- A C++ compiler (e.g.
  [clang](https://clang.llvm.org)/[gcc](https://gcc.gnu.org))
- The [meson build system](https://mesonbuild.com/Quick-guide.html)

### Runtime Dependencies

- The [wxWidgets](https://wxwidgets.org) GUI library

## Getting the Code

To get the code to your machine, you have a few different options. Which one is
best depends on your usecase.

### Using a Release Archive (Recommended)

If you want a stable release version, it's probably best if you download the
archive from your resired release from the [releases
page](https://github.com/tifrueh/conjugator/releases).

### Building off Source Control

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
  from this branch if you want to contribute to the development of Conjugateur
  or if you want to see where development is going at this current point in
  time. This branch is *highly* unstable.

- *v1*: This is where some new features/bugfixes from the `development` branch
  are backported onto the first version of the application. Note that this
  branch will most likely become unmaintained soon.

## Building the app

### Platform-Agnostic Build Instructions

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

And that's it. There should now be an executable file `conjugateur` in your
build directory.

If you want to alter the build in some way, you can either do that with
`meson`'s [builtin options](https://mesonbuild.com/Builtin-options.html), or
with the custom options provided by the Conjugateur project. These custom
options are as follows.

| Option            | Possible values           | Default   | Description                                   |
| ----------------- | ------------------------- | --------- | --------------------------------------------- |
| macos_min         | macOS versions, as number | 11        | The minimum macOS version supported           |
| macos_universal   | true / false              | false     | Whether to build a universal binary on macOS  |
| static_wxwidgets  | auto / enabled            | auto      | Whether to statically link wxWidgets          |

*Note: The options beginning with `macos_` are only available on macOS.*

### macOS-Specific Bundling Instructions

GUI apps on macOS are seldom simple executables, however. They are usually
packaged as an `.app` bundle. If that's something you want to do in your build
process, you can specify the `bundle_mac` build target at the compile step:

```console
$ meson compile bundle_mac
```

You should now have a macOS bundle called `Conjugateur.app` in your build
directory.

> [!NOTE]
>
> Note that this bundle will not run on any machine other than your own, except
> if you've made sure to statically link any non-system components.

If you then want to go further and encapsulate this bundle in a `.pkg` file, you
can do that using the `scripts/package_mac.sh` script. The options supported by
this script are documented in its `--help` message and the environment variables
it uses in a comment at its very beginning. Note that code signing and
notarisation are enabled by default, so if you don't have any Apple Developer
Certificate in your default keychain, the script will most likely fail.

### Windows-Specific Bundling Instructions

> [!NOTE]
>
> While it is probably possible to compile Conjugateur using a native Windows
> toolchain like Visual Studio, it has never been attempted by any member of
> this project. Using something like [MSYS2](https://www.msys2.org) is
> recommended.

The compilation process will generate a file by the name of `conjugateur.iss`,
located under `configuration-files` in the build directory. This file can be
used in conjunction with [InnoSetup](https://jrsoftware.org/isinfo.php) on
Windows to create an installer executable. Simply select this file when opening
InnoSetup and then hit compile.

Alternatively, the build system also includes a build target that will do this
for you if you have `iscc` in your PATH:

```console
$ meson compile bundle_win
```

> [!NOTE]
>
> Note that the application extracted from this bundle will not run on any
> machine other than your own, except if you've made sure to statically link any
> non-system components.

### A Note on GitHub Workflows

This repository includes a workflow which compiles Conjugateur for macOS and for
Windows whenever a new tag is pushed, so if you need additional inspiration on
how exactly to perform a build for one of those platforms, you can always take a
gander at those. :)

(They're in `.github/workflows/tag.yml`.)

## Installation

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
way](#linux-unix-based-oss-in-general), or you can use the .pkg.

### Windows

On Windows, the installation procedure depends on another piece of software,
InnoSetup, which can be used to compile an installation executable, as outlined
[here](#windows-specific-bundling-instructions). This installer can then be used
to install Conjugateur on Windows.
