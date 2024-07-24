There are two distinct sections in the application's GUI:

1. [**Category/tense selection**](#categorytense-selection)

2. [**Quiz**](#quiz)

## Category/tense selection

This panel is used to control the **Quiz** section of the app. Firstly, under
the header **Categories** you can select the kinds of verbs, and under the
header **Tenses** the tenses which will be used in the quiz.

The button **Next** generates a new quiz.

The button **Check** checks the correctness of the answers in the quiz and
marks them in different colours.

The button **Solutions** checks the verbs and also shows the correct solutions.

## Quiz

This panel displays a total of 15 text entries plus the infinitive, tense and
personal pronoun. You can now try to put the correct verb form into the text
entry and then use the buttons to the bottom left (see [previous
section](#categorytense-selection)) to check your answers or show the
solutions.

*Note: There is always exactly one correct solution which Conjugator recognises,
despite some languages naturally having multiple correct versions of a form.
This is by design, as it's easier to learn one preferred solution instead of
multiple ones. If you want to open a discussion on whether a solution should be
changed, feel free to open an
[issue](https://github.com/tifrueh/conjugator/issues).*

## Keyboard shortcuts

| Shortcut                       | Description                   |
| ------------------------------ | ----------------------------- |
| `Ctrl` + `1`                   | Select all verbs              |
| `Ctrl` + `2`                   | Select all tenses             |
| `Ctrl` + `0`                   | Unselect all verbs and tenses |
| `Ctrl` + `⏎ Enter`             | Generate new quiz             |
| `Ctrl` + `⇧ Shift` + `⏎ Enter` | Check answers                 |
| `Ctrl` + `S`                   | Show solutions                |
| `Ctrl` + `I`                   | Open **inspector**            |

_Note: `Ctrl` corresponds to `Command ⌘` on macOS systems_

## Inspector

There is also an additional window, called **inspector**, which can be used to
display the whole conjugation of a verb. This window is primarily intended to
be used by proofreaders who, by using the **inspector**, can view the entirety
of the database used by the app and therefore find mistakes (of which I'm sure
there are plenty) faster than by simply using the app. The **inspector** can of
course also be used to help out while learning the conjugations.

_Note to proofreaders: If you were to find any misspelt forms via the
**inspector** or otherwise, please do not hesitate to open an
[issue](https://github.com/tifrueh/conjugator/issues) to let me know. Please
also read [Contributing](03-Contributing)._
