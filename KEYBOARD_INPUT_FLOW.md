# Selkies Keyboard Input Flow

This note traces how browser key presses and releases are captured in Selkies,
sent to the Python backend, and injected into a Wayland desktop.

## Frontend capture

Keyboard input is handled in `addons/selkies-web-core/lib/input.js`.

`Input.attach_context()` registers:

- `window` `keydown` -> `_handleKeyDown`
- `window` `keyup` -> `_handleKeyUp`
- hidden `#keyboard-input-assist` `input` -> `_handleMobileInput`
- composition events -> `_compositionStart`, `_compositionUpdate`,
  `_compositionEnd`
- Linux `textInput` -> `_handleTextInput`

For normal desktop keyboard events:

1. `KeyboardUtil.getKeyCode(event)` prefers `event.code`, such as `KeyA` or
   `ShiftLeft`, and uses it as the physical-ish key identity for release
   tracking.
2. `KeyboardUtil.getKey(event)` prefers `event.key`, such as `a`, `A`, `č`, or
   `Enter`.
3. `KeyboardUtil.getKeysym(event)` maps that logical key to an X11 keysym via
   `DOMKeyTable` or `Keysyms.lookup()`.
4. `_sendKeyEvent(keysym, code, down)` stores the keysym by `event.code` while
   pressed, then sends one of:
   - `kd,<keysym>` for key down
   - `ku,<keysym>` for key up

The wire protocol carries keysyms, not browser physical key codes.

## Transport

In WebSocket mode, `addons/selkies-web-core/selkies-ws-core.js` creates an
`Input` instance with a send function that calls `websocket.send(message)`.

In WebRTC mode, `src/selkies/rtc.py` creates a data channel named `input`.
`src/selkies/webrtc_mode.py` routes received data-channel messages to
`input_handler.on_message`.

Both transports deliver the same text protocol to the backend.

## Backend dispatch

Backend keyboard handling lives in `src/selkies/input_handler.py`.

`WebRTCInput.on_message()` calls `_dispatch_message()`, which parses:

- `kd,<keysym>` as key down
- `ku,<keysym>` as key up
- `kr` as keyboard reset

For Wayland sessions, `kd` and `ku` are not injected immediately. They are queued
into `keyboard_queue`, and `_keyboard_worker()` processes them sequentially.

## Wayland injection

On Wayland, `WebRTCInput` creates a PixelFlux `ScreenCapture` instance as
`self.wayland_input`.

It also builds a reverse XKB mapping:

- keysyms -> scancodes in `self.wayland_scancode_map`
- keysyms that require shift in `self.wayland_shift_required_keys`

The current `cz-keyboard-fix` branch builds this keymap from:

- `XKB_DEFAULT_LAYOUT`, default `us`
- `XKB_DEFAULT_VARIANT`, default empty
- `XKB_DEFAULT_OPTIONS`, default empty

For a queued `kd` or `ku`:

1. `_keyboard_worker()` tracks active modifiers.
2. Printable Unicode keysyms with no active modifiers are buffered.
3. The buffer is flushed as text via `wtype -- <text>` or, when KWin fallback is
   enabled, via clipboard paste injection.
4. Non-buffered keysyms call `send_x11_keypress(keysym, down=...)`.
5. In Wayland mode, `send_x11_keypress()` looks up the keysym in
   `wayland_scancode_map`.
6. If a scancode is found and no fallback is forced, Selkies calls:

```python
self.wayland_input.inject_key(scancode, 1 if down else 0)
```

If no scancode is available, or if text fallback is required, Selkies tries to
convert the keysym back to text and inject it with `wtype` or clipboard paste.

## Non-US Keyboard Caveat

The current architecture mixes two different concepts:

- browser logical text identity from `event.key`
- server-side physical key injection through Wayland scancodes

Because the wire protocol sends keysyms rather than physical browser
`event.code`, the browser has already applied the client-side keyboard layout
before the backend sees the event. The Wayland backend then tries to reverse-map
that logical keysym into a server-side scancode using its XKB layout.

That can work for simple cases, but it is fragile for non-US layouts:

- characters that need AltGr, dead keys, or compose behavior may not map cleanly
  back to a single scancode
- key release matching is tracked by `event.code` on the frontend but only the
  keysym is sent to the backend
- printable characters may bypass key release entirely through the Unicode text
  fallback path

For robust non-US keyboard support, the design likely needs to separate:

- physical key events for shortcuts, modifiers, and keys that must behave like
  held keys
- text input events for committed Unicode text, IME, dead-key, compose, and
  layout-specific characters

## Suspicious Hidden Input Path

`selkies-ws-core.js` and `selkies-wr-core.js` attach additional listeners to
`#keyboard-input-assist` and call:

- `inputInstance._typeString(...)`
- `inputInstance._guac_press(...)`
- `inputInstance._guac_release(...)`

Those methods were not found on the `Input` class in
`addons/selkies-web-core/lib/input.js` at the time this note was written. That
path should be checked before relying on hidden input assist for keyboard
layout fixes.
