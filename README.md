> **Discontinued / archived — personal experimental project, no longer maintained**

# Jarvis

Jarvis was a personal experiment in controlling a Mac by voice. It listened locally for “Hey Jarvis” with openWakeWord, then started an ElevenLabs Realtime conversation. The agent could take requests in Portuguese or English and was prompted to reply in Brazilian Portuguese.

The experiment explored when a voice assistant should call a tool immediately, ask for permission, or hand off a longer task. For example, “passa o slide” should advance the presentation directly, while “onde o Jarvis define o prompt?” should start a background search and leave the conversation open.

<img src="docs/overlay.png" width="525" alt="Jarvis overlay showing microphone and voice levels, a running job and a completed job">

## Architecture

1. **Activation.** The menu bar app in [`jarvis/__main__.py`](jarvis/__main__.py) waits for the local wake word detector or **Talk now**. Selecting a microphone changes the system input for all apps.
2. **Voice.** [`jarvis/audio.py`](jarvis/audio.py) uses Apple's voice processing for echo cancellation. During a session it streams 16 kHz mono audio to ElevenLabs and plays 44.1 kHz replies. The user can interrupt playback.
3. **Tool calls.** [`jarvis/agent.py`](jarvis/agent.py) defines the prompt and Realtime model. The app registers local handlers for macOS controls, browser actions, slides, Spotlight searches and the document in front. Each handler returns its result to the agent.
4. **Background work.** [`jarvis/jobs.py`](jarvis/jobs.py) runs Claude Code for research, document edits and coding tasks. Desktop tasks use Codex. Results reach the conversation during a pause or play as speech if the session has ended. [`jarvis/overlay.py`](jarvis/overlay.py) shows audio levels and job status.

Document edits start with a snapshot of the containing folder. Coding jobs use a separate Git worktree. The publish tool checks for spoken approval before pushing a branch and opening or updating a pull request. Only use trusted repositories. Their build and test commands run with your local credentials.

## Running on macOS

Use a Mac with a microphone, Python 3.12 and [uv](https://docs.astral.sh/uv/). From the repository root, install the locked dependencies.

```sh
uv sync --locked
```

Set `ELEVEN_LABS_API_KEY` in the environment. The app also checks `~/.claude/.env` for that key. The original setup used a custom voice. If your account cannot access it, set the `VOICE_ID` constant in [`jarvis/agent.py`](jarvis/agent.py) to a voice available to you.

**Before starting**, choose an ElevenLabs workspace where it is safe to create or update the agent named `Jarvis` and client tools matched by name. Startup syncs these definitions even before the first wake word. Conversations use credits, and tool results can include local file paths, clipboard contents or browser text.

```sh
uv run python -m jarvis
```

Grant microphone access to the app running Jarvis. Some tools also need Accessibility, Automation or Screen Recording permissions. Say “Hey Jarvis” or choose **Talk now** in the menu bar. Press **Esc** to end the session and cancel desktop jobs. An idle session closes after about 12 seconds. Use **Cancel all jobs** to stop other work.

For optional tools, sign in to the corresponding command-line programs and make sure they are on your `PATH`.

- `claude` handles lookups, screen descriptions and background research or edits.
- `codex` needs computer use configured for desktop tasks.
- `git` manages coding worktrees. Publishing also needs `gh` and push access. Jarvis looks for repositories in `~/.t3/projects` and `~/Code` or accepts a path inside a checkout.

## Local checks

The test suite runs without an ElevenLabs key. Wake word tests use the macOS `say` command to synthesize speech.

```sh
uv run pytest
uvx ruff check .
uvx ruff format --check .
```

## Scenario evaluations

[`scenarios/battery.toml`](scenarios/battery.toml) contains Portuguese conversations and their expected tool calls, arguments, forbidden actions and reply patterns. List the cases offline with the following command.

```sh
uv run python scripts/scenarios.py --list
```

A live evaluation uses `ELEVEN_LABS_API_KEY` and **spends ElevenLabs credits**. [The runner](scripts/scenarios.py) creates or updates a separate `Jarvis scenarios` agent with its own tool definitions. It sends text turns and returns canned results for client tool calls. The evaluation measures tool choice and replies without running local actions or testing audio.

```sh
# Run a subset three times to check consistency.
uv run python scripts/scenarios.py --only slide-next,code-other-repo --repeat 3

# Run the full battery.
uv run python scripts/scenarios.py
```

Use `--no-sync` to reuse an existing scenario agent without uploading changes. The runner reports skipped cases when required tools are unavailable and exits with a nonzero status on failures or errors.
