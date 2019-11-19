## Table of Contents

* [Feature Flags](#feature-flags)
* [Modules](#modules)
  * [Module `input`](#module-input)
  * [Module `event`](#module-event)

## Feature Flags

* Removed `cursor`, `style`, `terminal`, `screen` and `input` feature flags.
  * All the functionality is included by default and there's no way how to disable it.
* New feature flag `event-stream`.
  * Provides `EventStream` (`futures::Stream`) that can be used for asynchronous event reading.

### Motivation

* The previous features flags were getting unmanageable (cyclic dependencies, ...).
* Crossterm has shrunk a few thousand lines of code since the feature flags were introduced. 
* Easier development on our side, easier usage on your side.

Why did we introduce `event-stream` feature flag?

* The `event-stream` brings `futures` crate dependency.
* The number of crates you have to compile is roughly doubled with this feature and the compile-time is 4x longer.

## Modules

### Module `input`

The whole `input` module was removed. To be more precise, replaced with the brand new
`event` module with lots of new features.

### Module `event`

#### Simplistic API `poll(Duration)` and `read`.
We have designed a new API that is flexible, easier to use. This API can be used in both asynchronous and synchronous environments. Check the [examples](https://github.com/crossterm-rs/crossterm/tree/master/examples) folder for the implementation details of functions (`event-*`).

* The [`read`](fn.read.html) function returns an [`Event`](enum.Event.html) immediately
(if available) or blocks until an [`Event`](enum.Event.html) is available.
* The [`poll`](fn.poll.html) function allows you to check if there is or isn't an [`Event`](enum.Event.html) available
within the given period of time. In other words - if a subsequent call to the [`read`](fn.read.html)
the function will block or not.

##### Async API
When enabling this flag you can use `event::EventStream` which produces `Result<Event>`.

#### Terminal Resize Events

Terminal resize events can be captured when the size of the terminal is adjusted. For UNIX systems, crossterm captures resize signals with the [signal-hook](https://docs.rs/signal-hook/0.1.11/signal_hook/iterator/struct.Signals.html#mio-support) MIO extension. With windows, these are sent along in the [INPUT_RECORD](https://docs.microsoft.com/en-us/windows/console/input-record-str).

#### Advanced Modifier (ALT, SHIFT, CTRL) support, for both key and mouse buttons.

First crossterm stored the modifier information like `InputEvent::Key(KeyEvent::Ctrl(char))`, `InputEvent::Key(KeyEvent::Alt(char))`, `InputEvent::Key(KeyEvent::ShiftLeft)` etc... However, it would be a maintenance hell, if we had to keep track of all the keys with all the possible modifiers. Therefore, we moved the modifier information out of the `KeyEvent` into its own type, `KeyModiefier`. This type is sent along with the key and mouse events, and contains three fields: `ALT`, `CTRL`, `SHIFT`. It uses [bitflags](https://docs.rs/bitflags/1.2.1/bitflags/) and therefore can it contain multiple modifiers at the same time.

#### Less Resource-Consuming event handling

UNIX systems send events in the form of signals, and or over the TTY. To read events, you need to do a `read` operation or set up a `thread` to listen for the signal events. And so in the previous versions, this is what crossterm did.

However, we've put this time behind us, and are now using a `poll/read` API that no longer works with a thread, spinning loop, or short polling. 

##### Platform Specifics

**UNIX** 

Uses [MIO](https://docs.rs/mio/) to poll more efficiently for events. With that, we use the [signal-hook](https://docs.rs/signal-hook/0.1.11/signal_hook/iterator/struct.Signals.html#mio-support) crate to catch system signals. We only handle the terminal resize (SIGWINCH) signal. 

**Windows** 

Uses [WaitForMultipleObjects](https://docs.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-waitformultipleobjects), with this call we wait for a signal from eighter the input HANDLE or a semaphore HANDLE. 

When we receive a signal from the input HANDLE, we do a check with [GetNumberOfConsoleInputEvents]() to check if there is actually something to read, if there is we can perform a read with [ReadConsoleInputW]() to read the available event.

The semaphore HANDLE can be used to cancel the waiting for signals. We no longer use a spinning loop to check if there are events to read and use proper signaling. 