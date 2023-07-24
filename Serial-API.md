# Settings

Settings are accessed using the `VAR` prefix.



Setting parameters and layout data is stored in the program memory. **This means there's a limit of as low as 10,000 writes**. Excessive commits can degrade the hardware prematurely.

Settings begin with a `VAR` command, followed by

Set a setting using
<pre lang="hbs">CML B1 {{id}} {{value}}</pre>
Retrieve settings using
<pre lang="hbs">CML B2 {{id}}</pre>

## Setting IDs

| Setting | ID | Type | Description |
| ------- | -- | ---- | ----------- |
| `enableSerialLog` | `0x01` | `bool` |
| `enableSerialRaw` | `0x02` | `bool` |
| `enableSerialChord` | `0x03` | `bool` | Outputs chords to serial |
| `enableSerialKeyboard` | `0x04` | `bool` |
| `enableSerialMouse` | `0x05` | `bool` |
| `enableSerialDebug` | `0x06` | `bool` |
| `enableSerialHeader` | `0x07` | |
| `enableHidKeyboard` | `0x0a` | |
| `pressThreshold` | `0x0b` | |
| `releaseThreshold` | `0x0c` | |
| `enableHidMouse` | `0x14` | |
| `scrollDelay` | `0x15` | |
| `enableSpurring` | `0x1e` | |
| `spurKillerToggle` | `0x1f` | |
| `spurKiller` | `0x20` | |
| `enableChording` | `0x28` | |
| `charKillerToggle` | `0x29` | |
| `charCounterKiller` | `0x2a` | |

# Layout

Get a layout assignment
<pre lang="hbs">CML B3 {{layer}} {{value}}</pre>
Set a layout assignment
<pre lang="hbs">CML B4 {{layer}}</pre>