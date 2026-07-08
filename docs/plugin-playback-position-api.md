# Plugin playback position API

## Goal

Expose the current playback caret position to MuseScore 3-style QML plugins without letting raw player updates directly drive plugin code.

The playback engine and notation UI already maintain the position. Plugins now get a read-only snapshot from the `MuseScore` root object and a coalesced change signal.

## Plugin author API

These members are exposed directly on the plugin root `MuseScore { ... }` object. They are read-only from QML.

| Name | QML type | Meaning |
| --- | --- | --- |
| `isPlaying` | `bool` | `true` while playback is currently running, otherwise `false`. |
| `playbackPosition` | `real` | Current playback time in seconds from the start of playback. |
| `playbackPositionTick` | `int` | Current score tick in the written score. This converts the current playback time through the active notation playback model. |
| `playbackPositionUTick` | `int` | Current played tick in the unfolded playback timeline, including repeat expansion. |
| `playbackPositionFraction` | `Fraction` | Current written score position as a plugin API `Fraction`. Use `numerator` and `denominator` to inspect it. |

The following signal was added:

- `playbackPositionChanged()`: emitted when the playback position, playback status, or active notation changes.

### Choosing a position value

Use `playbackPosition` when the plugin needs elapsed playback time in seconds, for example for a timer or external synchronization by wall-clock time.

Use `playbackPositionTick` when the plugin needs to find a position in the written score, for example to compare against cursor ticks, element ticks, or selection positions.

Use `playbackPositionUTick` when repeats matter as separate visits. For example, if playback repeats a section, the written score tick may move back, but the unfolded tick continues through the playback timeline.

Use `playbackPositionFraction` when the plugin already works with MuseScore plugin `Fraction` objects. This object exposes:

| Name | QML type | Meaning |
| --- | --- | --- |
| `numerator` | `int` | Fraction numerator. |
| `denominator` | `int` | Fraction denominator. |

### Minimal plugin example

This example prints a throttled stream of playback positions while playback runs:

```qml
MuseScore {
    version: "4.7"
    description: "Playback position logger"
    menuPath: "Plugins.Playback Position Logger"

    onPlaybackPositionChanged: {
        if (!isPlaying)
            return

        var f = playbackPositionFraction
        console.log("seconds:", playbackPosition,
                    "tick:", playbackPositionTick,
                    "utick:", playbackPositionUTick,
                    "fraction:", f.numerator + "/" + f.denominator)
    }
}
```

### Polling example

Plugins may also read the properties on demand. This is useful for a dialog plugin with its own UI timer:

```qml
import QtQuick 2.15

MuseScore {
    version: "4.7"
    pluginType: "dialog"
    description: "Playback position watcher"
    menuPath: "Plugins.Playback Position Watcher"

    property real lastPlaybackSeconds: 0
    property int lastPlaybackTick: 0

    Timer {
        interval: 100
        running: true
        repeat: true

        onTriggered: {
            lastPlaybackSeconds = playbackPosition
            lastPlaybackTick = playbackPositionTick
        }
    }
}
```

### Runtime behavior

The properties return a snapshot of the current playback state. If there is no active notation or no playback object, the numeric properties return `0` and `isPlaying` returns `false`.

`playbackPositionChanged()` is coalesced before it reaches plugin QML. A plugin should not assume that it receives every raw playback engine update. It should read the current property values inside the handler.

The signal is suitable for UI updates and light synchronization work. Heavy work should be deferred or throttled by the plugin because plugin QML still runs on the UI/plugin side.

## Implementation notes

The API lives in:

- `src/engraving/api/v1/qmlpluginapi.h`
- `src/engraving/api/v1/qmlpluginapi.cpp`

The plugin API object reads the current player position through `context()->playbackState()`. This keeps it aligned with the existing playback toolbar and notation view rather than introducing a separate provider.

Tick conversion uses the current notation playback object:

```cpp
context()->currentNotation()->masterNotation()->playback()
```

That is important because `INotationPlayback::secToTick()` and `secToPlayedTick()` know how to translate seconds through the active repeat playback state.

## Notification throttling

Raw playback position updates can arrive more often than plugins should be asked to handle. The API therefore coalesces notifications through a single-shot timer with a 33 ms interval. This gives plugins roughly 30 Hz position updates while keeping the latest position available through the property getters.

Plugin code still runs on the QML/UI side. The design avoids calling plugin handlers from audio or playback internals, but a slow plugin can still make its own QML/UI handling sluggish.

## Design choice

No new provider thread or shared-memory layer was added. In the current plugin model, QML callbacks still have to execute on their owning thread, so a separate provider thread would not isolate slow plugin handlers. The lighter snapshot-plus-throttled-signal approach gives plugins the needed data while preserving the existing playback ownership model.
