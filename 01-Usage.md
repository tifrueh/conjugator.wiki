## Graphical User Interface

There are two distinct sections in the application's GUI:

1. [**Sélection des verbes/temps**](#sélection-des-verbestemps)

2. [**Quiz**](#quiz)

### Sélection des verbes/temps

This panel is used to control the **Quiz** section of the app. Firstly, under
the header **Types de verbes** you can select which kinds of verbs will be used
in the quiz and under the header **Temps** you can select the tenses which will
be used in the quiz.

There is also the header **Paramètres additionels**, under which you can select
if you want the infinitives to appear in German. This feature can be used to
train translations in addition to conjugations.

The button **Gérer** generates a new quiz.

The button **Contrôler** checks the correctness of the answers in the quiz and
marks them in different colours.

The button **Solutions** checks the verbs and also shows the correct solutions.

### Quiz

This panel displays a total of 15 text entries plus the infinitive, tense and
personal pronoun. You can now try to put the correct verb form into the text
entry and then use the buttons to the bottom left (see [previous
section](#sélection-des-verbestemps)) to check your answers or show the
solutions.

## Keyboard shortcuts

| Shortcut                       | Description                   |
| ------------------------------ | ----------------------------- |
| `Ctrl` + `1`                   | Select all verbs              |
| `Ctrl` + `2`                   | Select all tenses             |
| `Ctrl` + `0`                   | Unselect all verbs and tenses |
| `Ctrl` + `⏎ Enter`             | Generate new quiz             |
| `Ctrl` + `⇧ Shift` + `⏎ Enter` | Check answers                 |
| `Ctrl` + `S`                   | Show solutions                |
| `Ctrl` + `I`                   | Open **Inspecteur**           |

_Note: `Ctrl` corresponds to `Command ⌘` on macOS systems_

## Inspecteur

There is also an additional window, called **Inspecteur**, which can be used to
display the whole conjugation of a verb. This window is primarily intended to
be used by proofreaders who, by using the **Inspecteur**, can view the entirety
of the database used by the app and therefore find mistakes (of which I'm sure
there are plenty) faster than by simply using the app. The **Inspecteur** can
of course also be used to help out while learning the conjugations.

_Note to proofreaders: If you were to find any misspelt forms via the
**Inspecteur** or otherwise, please do not hesitate to open an
[issue](https://github.com/tifrueh/conjugateur/issues) to let me know._

## Dark Mode on Windows

The graphics framework used by Conjugateur doesn't officially support dark mode
on Windows, but experimental support can be enabled by setting the
`wx_msw_dark_mode` environment variable to one of the following values:

| Value | Effect                                                                    |
| ---   | ---                                                                       |
| `1`   | Enable unofficial support of dark mode if the system is set to dark mode. |
| `2`   | Use dark mode unconditionally.                                            |

See also <https://docs.wxwidgets.org/latest/classwx_system_options.html>.

## Configuration

### Options

Conjugateur supports a very limited set of configuration options:

| Option                  | Default | Description                                                                                                                                                                                                                       |
| ---                     | ---     | ---                                                                                                                                                                                                                               |
| checkForUpdateOnStartup | 1       | Set to `1` to always check for updates on startup, and to `0` to skip the update check. Note that this initial run will, in contrast to manual ones triggered through the menu bar, not show a popup if *no* update is available. |
| disableUpdateChecker    | 0       | Set to `1` to entirely remove any update-checking functionality from Conjugateur, and to `0` to enable update-checking.                                                                                                           |

### File Format

The configuration mechanism is provided by
[wxConfigBase](https://docs.wxwidgets.org/latest/classwx_config_base.html) and
is very bare-bones. It relies on files with simple `option=value` definitions on
each line on macOS and Linux and in the Registry on Windows. The default file
paths are the following:

| Platform | Path                                                |
| ---      | ---                                                 |
| macOS    | `~/Library/Preferences/ch.tifrueh.conjugateur.conf` |
| Linux    | `~/.config/conjugateur.conf`                        |
| Windows  | N/A                                                 |

*Note: After you have first opened Conjugateur, the files above should already
have been created, so you can look at their format there as well.*
