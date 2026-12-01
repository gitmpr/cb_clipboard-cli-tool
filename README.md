# cb: clipboard CLI tool (bash, Xorg, xclip variant)

This branch is a legacy variant of [cb](../../tree/main) for environments where the terminal does not support OSC 52, such as gnome-terminal (and other VTE-based terminals) on an Xorg session. Instead of OSC 52 escape sequences, it reads and writes the X11 clipboard with `xclip`.

It is pure bash. The Go binary and the fish implementation live on the `main` branch only.

Trade-off compared to `main`: clipboard access goes through the local X server, so it does not work over SSH or inside containers without X forwarding.

## Requirements

- bash
- `xclip`
- An X11 session (`DISPLAY` must be set)
- `setsid` (util-linux)

## Tools

### cb

Copies or pastes depending on how it is invoked.

```
echo "some text" | cb          # copy from stdin
cb file.txt                    # copy file contents
cb "literal string"            # copy a string (as long as it is not an existing file path)
cb -s file.txt                 # force copy as string (not file contents)
cb -r file.txt                 # copy absolute path of file
cb | grep pattern              # paste to a command
cb > output.txt                # paste to file
echo -n "" | cb                # clear the clipboard
```

| Flag | Description |
|------|-------------|
| `-s` | Treat argument as a literal string, not a file path |
| `-r` | Copy the absolute path of the file instead of its contents |
| `-h` | Show help |

Flags can appear before or after the argument. `cb` is meant for interactive use, since it picks copy or paste mode from whether stdin and stdout are terminals.

### cbr

Copies the real path of a file, or of the current directory when called without an argument. Directories get a trailing slash.

```
cbr                            # copy $PWD/
cbr notes.txt                  # copy /abs/path/to/notes.txt
```

## Installation

Both scripts work as standalone executables or as sourced bash functions.

```bash
cp bash/cb bash/cbr ~/.local/bin/
```

or, in `~/.bashrc`:

```bash
source /path/to/bash/cb
source /path/to/bash/cbr
```

## How it works

Copying pipes the content into `xclip -selection clipboard -in`. xclip forks a background process that owns the selection until another program takes it over. It is started under `setsid` so the clipboard survives closing the terminal, and its output streams are detached so it never holds a pipe open.

Pasting runs `xclip -selection clipboard -out`. An empty clipboard pastes as empty output.

## Environment variables

| Variable | Description |
|----------|-------------|
| `CB_DEBUG` | Set to `1` to enable debug output |

## Testing

The test suite needs `python3`, `pexpect`, `xclip` and an X display. Run it against a throwaway Xvfb display so your real clipboard is left alone:

```bash
cd bash
xvfb-run -a python3 cb_test_framework.py --cb-path ./cb
```

## License

MIT
