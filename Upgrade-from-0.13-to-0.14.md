
## Table of Contents

* [Release Notes](#1-release-notes)
  * [New API]()
  * [Terminal Resize Events]()
  * [Advanced Modifier Support]()
  * [Less Resource-Consuming]()
  * [Event Polling]()
* [Feature Flags](#feature-flags)
* [Modules](#modules)
  * [Module `input`](#module-input)
  * [Module `event`](#module-event)

# 1. Release Notes
The following chapter contains explanation of new features, and how we implemented those.

## 1.1 Events

### 1.1.1 New Event API
We designed a new event reading API which is flexible and easier to use. This API can be used in both asynchronous and synchronous environments. Please have a look over at the [examples](https://github.com/crossterm-rs/crossterm/tree/master/examples) (`event-*`) for detailed implementations.

_The API consists of two functions:_
* The [`read`](fn.read.html) function returns an [`Event`](enum.Event.html) immediately
(if available) or blocks until an [`Event`](enum.Event.html) is available.
* The [`poll`](fn.poll.html) function allows you to check if there is or isn't an [`Event`](enum.Event.html) available
within the given period of time. In other words - if a subsequent call to the [`read`](fn.read.html)
the function will block or not.

#### Async API
You can enable the `event-stream` feature flag for `event::EventStream`, which implements `future::Stream`, and produces `Result<Event>` s'.

### 1.1.2 Terminal Resize Events

This update includes terminal resize events. Terminal resize events can be captured when the size of the terminal is adjusted.  And are sent along the other events as `Event::Resize(x, y)`. For UNIX systems, crossterm captures resize signals with the [signal-hook](https://docs.rs/signal-hook/0.1.11/signal_hook/iterator/struct.Signals.html#mio-support) MIO extension. With windows, these are sent along in the [INPUT_RECORD](https://docs.microsoft.com/en-us/windows/console/input-record-str). 

### 1.1.3 Advanced Modifier Support

A modifier is a key like ALT, SHIFT, CTRL, META which can be pressed alongside another key. This update introduces advance modifier support for both mouse and key events. 

Crossterm used to stored modifier information like:

```rust
InputEvent::Key(KeyEvent::Ctrl(char))
InputEvent::Key(KeyEvent::Alt(char))
InputEvent::Key(KeyEvent::ShiftLeft)
``` 

However, it would be a maintenance hell, if we had to keep track of all the keys with all the possible modifiers. And therefore also limited to the number of combinations we implement. 

Therefore, we moved the modifier information out of the `KeyEvent` into its own type, `KeyModifier`. This type is sent along with the key and mouse events, and contains three fields: `ALT`, `CTRL`, `SHIFT`. It uses [bitflags](https://docs.rs/bitflags/1.2.1/bitflags/) and therefore can it contain multiple modifiers at the same time.

### 1.1.4 Less Resource-Consuming

UNIX systems send events in the form of signals, and or over the TTY. To read events, you need to do a `read` operation or set up a `thread` to listen for the signal events. And so in the previous versions, this is what crossterm did.

However, we've put this time behind us, and are now using a `poll/read` API that no longer works with a thread, spinning loop, or short polling. See next chaptar.

### 1.1.5 Event Polling

Let's talk about how crossterm polled for events. 

**UNIX**

It uses [MIO](https://docs.rs/mio/) to poll more efficiently for events. With that, we use the [signal-hook](https://docs.rs/signal-hook/0.1.11/signal_hook/iterator/struct.Signals.html#mio-support) crate to catch system signals. We only handle the terminal resize (SIGWINCH) signal. 

**Windows**

It uses [WaitForMultipleObjects](https://docs.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-waitformultipleobjects), with this call we wait for a signal from eighter the input HANDLE or a semaphore HANDLE. 

When we receive a signal from the input HANDLE, we do a check with [GetNumberOfConsoleInputEvents]() to check if there is actually something to read, if there is we can perform a read with [ReadConsoleInputW]() to read the available event.

The semaphore HANDLE can be used to cancel the waiting for signals. We no longer use a spinning loop to check if there are events to read and use proper signaling. 

### 1.1.6 Improved Event Parser

TODO: SECTION ABOUT ANES and new event parser.

## 1.2 Removed screen module

The 'screen' module is no longer with us. The functionality remains and has been moved to the 'terminal' module. We did this because the 'screen' module does not add much value, and exists because of historical reasons. 

## 1.3 New Cursor Commands

New cursor commands have been added. These commands make it easier to work with the terminal cursor. These are: `MoveToColumn`, `MoveToNextLine` and `MoveToPreviousLine`. I think the names speak for themselves otherwise you can check the documentation for more information.

# 2. Migrations
In this chapter you can find notes on how to migrate to crossterm 0.14.

## 2.1 Feature Flags

* Removed `cursor`, `style`, `terminal`, `screen` and `input` feature flags.
  * All the functionality is included by default and there's no way to disable it.
* New feature flag `event-stream`.
  * Provides `EventStream` (`futures::Stream`) that can be used for asynchronous event reading.

### Motivation

* The previous features flags were getting unmanageable (cyclic dependencies, ...).
* Crossterm has shrunk a few thousand lines of code since the feature flags were introduced. 
* Easier development on our side, easier usage on your side.

Why did we introduce `event-stream` feature flag?

* The `event-stream` brings `futures` crate dependency.
* The number of crates you have to compile is roughly doubled with this feature and the compile-time is 4x longer.

## 2.2 Removed `TerminalInput`

Terminal Input and all of it's functions are removed:
* `read_line()`, `read_char()`, `enable_mouse_modes()`, `disable_mouse_modes()`, `read_sync`, `read_async`

Those functions can be replaced with the following implementations:

_replacement of `read_char()`_
```rust
pub fn read_char() -> Result<char> {
    loop {
        if let Ok(Event::Key(KeyEvent {code: KeyCode::Char(c), .. })) = event::read()
        {
            return Ok(c);
        }
    }
}
```

_replacement of `read_line()`_
```rust
pub fn read_line() -> Result<String> {
    let mut line = String::new();
    while let Event::Key(KeyEvent { code: code, .. }) = event::read()? {
        match code {
            KeyCode::Enter => {
                break;
            },
            KeyCode::Char(c) => {
                line.push(c);
            },
            _ => {}
        }
    }

    return Ok(line);
}
```

Alternatively you could use the standard library:

```rust
fn read_line(&self) -> Result<String> {
	let mut rv = String::new();
	io::stdin().read_line(&mut rv)?;
	let len = rv.trim_end_matches(&['\r', '\n'][..]).len();
	rv.truncate(len);
	Ok(rv)
}
```

_replacement of `enable_mouse_modes()`_
```rust
use crossterm::event;

execute!(io::stdout(), event::EnableMouseCapture)?;
```

_replacement of `disable_mouse_modes()`_
```rust
use crossterm::event;

execute!(io::stdout(), event::DisableMouseCapture)?;
```

_replacement of `read_sync()`_
```rust
use crossterm::event;

let event = event::read()?;
```

_replacement of `read_async()`_
```rust
use crossterm::event;

if poll(Duration::from_millis(0))? {
    // Guaranteed that `read()` wont block if `poll` returns `Ok(true)`
    let event = event::read()?;
}
```
_Replacement of modiefiers entry `KeyEvent` enum_

```
match event {
    Event::Key(KeyEvent { modifiers: KeyModifiers::CONTROL, code }) => { }
    Event::Key(KeyEvent { modifiers: KeyModifiers::Shift, code}) => { }
    Event::Key(KeyEvent { modifiers: KeyModifiers::ALT, code }) => { }
}
```

For more examples please have a look over at the [examples](https://github.com/crossterm-rs/crossterm/tree/master/examples) directory.

## 2.3 Moved 'screen' module into 'terminal'

`screen::LeaveAlternateScreen` => `terminal::LeaveAlternateScreen`
`screen::EnterAlternateScreen` => `terminal::EnterAlternateScreen`

### 2.3.1 Removed `RawScreen`
When you used `RawScreen::into_raw_mode()` you got a `RawScreen` object back, if it went out of the scope, the raw screen would be disabled again. This type didn't server any purpose other than to bother the user because one had to keep it around like this:

```rust
let _ = RawScreen::into_raw_mode();
```

**New way**
This is inconvenient and created a lack of clarity for some users. And because we want to make the API simpler, we decided to make two functions. One to enable raw mode `terminal::enable_raw_mode()` and one to go out of raw mode `terminal::disable_raw_mode()`.  No state is kept, and the user is responsible for disabling raw modes.