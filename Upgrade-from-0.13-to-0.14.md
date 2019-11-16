## Table of Contents

* [Feature Flags](#feature-flags)
* [Modules](#modules)
  * [Module `input`](#module-input)
  * [Module `event`](#module-event)

## Feature Flags

* Removed `cursor`, `style`, `terminal` and `screen` feature flags 
  * All the functionality is included by default and there's no way how to disable it.
* Removed `input` feature flag 
* New feature flag `event`
  * Enables `event` module and allows you to handle events like key input, mouse input, and terminal resize.
* New feature flag `async-event`
  * Auto enables `event` feature and provides `EventStream` (`futures::Stream`) on top of the `event` module that can be used for asynchronous event reading.

### Motivation

* The previous features flags were getting unmanageable
* Death code is getting compiled away anyways
* Other modules than the `event` module, is not depending on lots of external code, that is why we chose to keep the `event` flag and remove the other ones. 
* Crossterm has shrunk a few thousand lines of code since the feature flags were introduced.
* Easier development on our side.

Why did we keep `event` (old input flag) and introduced `async-event`?

* The `event` module brings some additional dependencies like `bitflags`, `parking_lot` and `mio`, and the most used module. That is styling.
* The `async-event` feature is introduced because not everyone wants to use async stuff and it also brings in the `futures` crate dependency. 

## Modules

### Module `input`

The whole `input` module was removed. To be more precise, replaced with the brand new
`event` module with lots of new features.

### Module `event`

#### Terminal Resize Events

Terminal resize events can be captured when the size of the terminal is adjusted. For UNIX systems, crossterm captures resize signals with the [signal-hook](https://docs.rs/signal-hook/0.1.11/signal_hook/iterator/struct.Signals.html#mio-support) MIO extension. With windows, these are sent along in the [INPUT_RECORD](https://docs.microsoft.com/en-us/windows/console/input-record-str).

#### Advanced Modifier (ALT, SHIFT, CTRL) support, for both key and mouse buttons.

First crossterm stored the modifier information like `InputEvent::Key(KeyEvent::Ctrl(char))`, `InputEvent::Key(KeyEvent::Alt(char))`, `InputEvent::Key(KeyEvent::ShiftLeft)` etc... However, it would be a maintenance hell, if we had to keep track of all the keys with all the possible modifiers. Therefore, we moved the modifier information out of the `KeyEvent` into its own type, `KeyModiefier`. This type is sent along with the key and mouse events, and contains three fields: `ALT`, `CTRL`, `SHIFT`. It uses [bitflags](https://docs.rs/bitflags/1.2.1/bitflags/) and therefore can it contain multiple modifiers at the same time.

#### Less Resource-Consuming event handling

UNIX systems send events in the form of signals, and or over the TTY. To read events, you need to do a `read` operation or set up a `thread` to listen for the signal events. And so in the previous versions this is what crossterm did.

However, we've put this time behind us, and are now using a `poll/read` API that no longer works with a thread or long polling. 

**_platform specifics_**

**UNIX** uses [MIO](https://docs.rs/mio/) to poll more efficiently for events. With that, we use the [signal-hook](https://docs.rs/signal-hook/0.1.11/signal_hook/iterator/struct.Signals.html#mio-support) crate to catch system signals. 

**Windows** uses [WaitForMultipleObjects](https://docs.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-waitformultipleobjects), with this call we wait for a signal from eighter the input HANDLE or a semaphore HANDLE. The semaphore HANDLE can be used to interupt the the waiting for events. We no longer use a spinning loop to check if there are events to read and use proper signaling. 

#### Simplistic API `poll(Duration)` and `read`.

#### Easier, flexible to useable**

- sync reading
- async reading

