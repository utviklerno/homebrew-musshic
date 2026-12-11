# Homebrew tap for musshic

An SSH-native music player for the terminal:
[utviklerno/musshic](https://github.com/utviklerno/musshic).

## Install

Homebrew 7 and later require trusting a third-party tap before its formulae are
loaded:

```bash
brew trust utviklerno/musshic
brew install utviklerno/musshic/musshic
```

Or tap first:

```bash
brew tap utviklerno/musshic
brew trust utviklerno/musshic
brew install musshic
```

Upgrade with `brew upgrade musshic`.

`ffmpeg` is installed automatically as a runtime dependency. On Linux, the
formula also pulls in `alsa-lib`.

## Uninstall

```bash
brew uninstall musshic          # binaries only
brew uninstall --zap musshic    # also remove local settings, cache and ~/.musshic
brew untap utviklerno/musshic   # optional: remove the tap
```

`--zap` deletes `~/.config/musshic`, `~/.cache/musshic` and `~/.musshic` for
the current user. Remote SSH hosts keep their own `~/.musshic`; remove it on
each host with `ssh HOST 'rm -rf ~/.musshic'` if you want it gone.

## Notes

- **MPRIS / media keys** are Linux-only (they need D-Bus).
- **Remote playback (`--remote`)** runs `musshic-remote` on the SSH host. The
  Homebrew build on macOS produces a macOS helper, so point
  `MUSSHIC_REMOTE_HELPER` at a Linux-built `musshic-remote` when the server is
  Linux. See the [macOS notes](https://github.com/utviklerno/musshic#macos-notes).
- Run `musshic selftest` after installing to check audio and tools.

## Development

```bash
brew install --build-from-source ./Formula/musshic.rb
brew test musshic
brew audit --new-formula --strict musshic
```
