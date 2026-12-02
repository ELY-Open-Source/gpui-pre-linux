# gpui-pre-linux

crates.io's `gpui-pre-linux` 0.3.15 with four changes for ELYTerminal, which takes it through `[patch.crates-io]`.

gpui's `ClipboardItem` holds text, an image and files together. On X11 the clipboard and the primary selection took only the text, and on Wayland they offered only text types and sent the text whatever type was asked for; reading took the text, else an image. kitty's clipboard protocol, OSC 5522, writes and reads them together. X11 now writes the text as `UTF8_STRING`, an image as its own type and files as `text/uri-list`, and reads each kind; Wayland offers each entry's types, sends each as asked, and reads each kind. One module turns paths into a URI list and back for both, the list Wayland's drags already sent.

On Wayland a modifier's key counts though no mask follows it, as an input method's virtual keyboard may send it: a shadow xkb state takes every key, and a key the masks left unanswered sets the modifiers it added before the next key or pointer event reads them; each mask still sets the window's state.

A Wayland window's callbacks are taken out of their cell before they run, as X11's are, so a callback that asks for a frame or registers another does not find the cell borrowed.

An X11 window under `_NET_WM_STATE_HIDDEN` reports itself hidden, as GNOME keeps a minimized window mapped.

Remove this fork once a gpui-pre release writes and reads a whole `ClipboardItem` on Linux, follows a modifier's key that comes without its mask on Wayland, calls a Wayland window's callbacks out of their cell, and hides an X11 window under `_NET_WM_STATE_HIDDEN`.
