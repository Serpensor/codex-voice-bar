# Codex Voice for Omarchy

## Start your work by speaking

Log in, click the speaker in the bar, and talk to Codex Voice. Keep your hands on the keyboard, switch to typing when you want, or mute the microphone with one click. The bar shows live microphone and playback levels, so you can see when audio is moving.

Codex Voice is a small Omarchy bar plugin that opens the Codex CLI's built-in `/voice` session in a background tmux session. It brings voice closer to the way you already use your desktop, without replacing your terminal or changing how Codex works.

## Install

Requirements: Omarchy with shell plugins, Python 3, `tmux`, PipeWire with PulseAudio compatibility, and a signed-in Codex CLI version that supports `/voice`.

```sh
omarchy plugin add https://github.com/Serpensor/codex-voice-bar.git --enable
```

The plugin manager installs the bar widget. Login startup is optional. To start the voice session automatically at graphical login:

```sh
python3 ~/.config/omarchy/plugins/serpensor.codex-voice/install.py --login
```

On first use, click the speaker icon to open the terminal and complete any Codex sign-in or setup prompt. The widget and login launcher use the normal Codex CLI permissions by default.

## What the bar does

- **Microphone icon:** click to mute or unmute the default input.
- **Speaker icon:** open the voice terminal, where you can see the conversation or type instead.
- **Waveforms:** show recent microphone and speaker activity.

The widget keeps a short audio-level history in memory. It reads microphone levels locally. Codex Voice streams microphone audio to the voice service as part of Codex voice mode.

## Permissions

By default, the login launcher starts Codex with its existing sandbox and approval settings. An optional `--full-access` setting starts Codex with approval prompts and sandboxing disabled, allowing voice requests to act with your Linux user permissions. Use that only if you intend to grant that access. A running session keeps the permissions it started with until it exits.

```sh
python3 ~/.config/omarchy/plugins/serpensor.codex-voice/install.py --login --full-access
```

## Manage the plugin

```sh
omarchy plugin disable serpensor.codex-voice
omarchy plugin enable serpensor.codex-voice
omarchy plugin update serpensor.codex-voice
omarchy plugin remove serpensor.codex-voice
```

Move the widget to another bar section with:

```sh
omarchy bar move serpensor.codex-voice --section right
```

Disable login startup while keeping the widget installed:

```sh
python3 ~/.config/omarchy/plugins/serpensor.codex-voice/install.py --disable-login
```

Stop the current voice session:

```sh
tmux -L omarchy-codex-voice kill-session -t '=codex-voice'
```

## Update from the manual installer

If you previously installed the widget manually, remove its old restore hook and plugin before installing the managed version:

```sh
rm ~/.config/omarchy/hooks/post-update.d/codex-voice-bar-restore
omarchy plugin remove local.codex-voice
omarchy plugin add https://github.com/Serpensor/codex-voice-bar.git --enable
```

If login startup was enabled before, install the new login launcher with `install.py --login`. Add `--full-access` only if you had explicitly chosen that mode and still want it.

## Compatibility

The launcher waits for the Codex terminal interface to become ready, then enters `/voice`. Changes to the Codex CLI's interactive interface may require an update to the launcher. If Codex opens a sign-in or setup prompt, click the speaker widget to open its terminal and finish setup.
