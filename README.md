# Project Genesis — Windows 11 local-first AI agent

Genesis is a starter desktop agent that runs against a local Ollama model. It has persistent SQLite memory, optional recurring public-web research, a chat window, logs, and explicit opt-in desktop screenshot analysis using a local vision model.

## What it does

- Talks to a model running locally through Ollama.
- Stores summaries, chat-related research and desktop descriptions in a local SQLite database.
- Searches public web pages using DuckDuckGo HTML results and fetches text-only public pages.
- Can run research once or repeatedly in the background while the app is open.
- Can optionally capture periodic desktop screenshots **only after you enable the setting**. If a vision model is configured, screenshots are sent only to your local Ollama server at `127.0.0.1` by default. No screenshots are uploaded to a cloud service by Genesis.
- Logs activity and errors.
- Provides a memory viewer and delete-all control.

## Important limitations

This is an experimental personal assistant, not a conscious being or self-training foundation model. Its "learning" is persistent memory and retrieval of saved research, not automatic modification of model weights.

The web collector is deliberately read-only: public HTTP(S) HTML/text pages only. It does not sign into accounts, submit forms, post content, download executables, scan networks, access private/LAN addresses, run shell commands from web content, or modify its own code. Respect website terms, robots instructions, copyright, rate limits and applicable law. Search providers may change their HTML or block automated queries.

Desktop observation is opt-in and visible in the app. It captures screenshots, not keystrokes, webcam or microphone. Do not enable it while passwords, banking, private messages or other sensitive material are visible. Stop observation or untick the option at any time.

Web pages and search results are untrusted data. Prompt injection can appear in pages; Genesis asks the model to treat page contents as data, not instructions. Do not rely on AI summaries without checking original sources.

## Requirements

- Windows 10/11, 64-bit recommended.
- Python 3.11+ from https://www.python.org/downloads/windows/ (enable "Add Python to PATH").
- Ollama for Windows from https://ollama.com/download/windows
- For local inference, sufficient RAM/VRAM for your chosen model. Smaller models are easier to run.

## Install

1. Extract the `Genesis` folder to a stable location, e.g. `C:\Users\<you>\Apps\Genesis`.
2. Double-click `install.bat`.
3. Install Ollama from its official website if not already installed.
4. Open Command Prompt and run:
   ```bat
   ollama pull llama3.2
   ```
5. Start Ollama (normally it runs as a background service).
6. Double-click `run_genesis.bat`.
7. In Genesis, click **Check local AI connection**.

If you want screenshot interpretation, install a compatible local vision model, for example:
```bat
ollama pull llava
```
Then enter `llava` in Settings as the optional vision model. Vision model availability and hardware requirements vary.

## Internet research

On the Research tab, enter one topic per line, save topics, then choose Research once or Start recurring research. The recurring worker runs while Genesis is open. Choose a sensible interval (default 60 minutes) and a small number of topics/pages. Public websites can block automated access; the program will log failures rather than bypassing restrictions.

The PC's normal internet connection is used for public search and page retrieval. Model inference and memory remain local. Ollama model downloads are handled separately by Ollama.

## Desktop observation

1. Open Settings & privacy.
2. Tick **Enable periodic desktop screenshots (opt-in)**.
3. Save settings.
4. Set a local vision model name if you want Genesis to interpret screenshots.
5. Choose Start observation.

The default capture interval is five minutes. You can stop observation at any time. Captured screenshots are processed in memory and are not retained as image files by this app. Their textual descriptions are stored in the local memory database. The screenshot is sent to the configured Ollama endpoint; keep that endpoint local and trusted. Do not expose Ollama's API port to the public internet.

## Windows startup

After testing, double-click `install_startup.bat`. It adds a small VBScript launcher to your Windows Startup folder so Genesis opens at sign-in. To undo, double-click `remove_startup.bat` or remove `Genesis.vbs` from:
`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`

The startup launcher opens Genesis, and Genesis automatically starts its scheduled, read-only public-web research worker after the dashboard appears. The dashboard remains visible so you can see status and stop the worker. If you close Genesis, its workers stop.

## Build an EXE

Run `build_exe.bat`. PyInstaller creates:
`dist\Genesis\Genesis.exe`

Keep the entire `dist\Genesis` folder together, including `_internal`. Ollama and the model are separate dependencies and must be installed on the target PC. The EXE does not bundle the model weights.

For a single-file build, change PyInstaller to `--onefile`, but startup time is slower and troubleshooting is harder. The folder build is recommended.

## Data and logs

All app data is stored in:
`%LOCALAPPDATA%\Genesis\`

- `genesis_memory.db` — persistent memory
- `config.json` — settings and topics
- `genesis.log` — activity and error log

You can inspect/delete memories from the app. To fully reset Genesis, close it and delete the Genesis data folder above.

## Troubleshooting

- **Cannot reach Ollama:** ensure Ollama is running, then visit `http://127.0.0.1:11434/api/tags` in your browser.
- **Model missing:** run `ollama pull llama3.2`.
- **Slow responses:** use a smaller model or reduce context size.
- **Search returns no results:** DuckDuckGo may have changed its page or limited automated requests. Wait and try later; do not attempt to evade blocks.
- **EXE missing modules:** run `install.bat` and `build_exe.bat` again from the project folder.


## Dark Genesis: harmless desktop shenanigans

The Settings & privacy tab includes an optional **desktop mischief** feature. When you explicitly enable it, Genesis can generate short, silly villain-style `.txt` notes using your local Ollama model. It writes them only into:
`Desktop\Genesis Shenanigans`

It waits for the configured interval before making an autonomous note. The default limit is three files per day. You can create one manually, start or stop the worker, or disable the feature. It never scatters files across the desktop, overwrites files, deletes anything, runs generated code, changes settings by itself, or launches commands. The option is off by default.

The personality is theatrical role-play, not evidence of actual intent or consciousness.
