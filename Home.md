# Wiki Documentation — Rice Wiki

Repository: Cody-will/rice
Source: https://github.com/Cody-will/rice
Generated at: 2026-09-20T19:43:50.057Z

---

## Table of Contents

- [Project Overview](#page-intro)
- [CLI Usage and Hyprland Integration](#page-cli-usage)
- [Architecture Overview](#page-arch-overview)
- [Module Map and Component Relationships](#page-module-map)
- [Wallpaper Management and Backends](#page-wall-management)
- [Theme Application and Bar Control](#page-theme-and-bar)
- [Session Startup Workflow](#page-session-startup)
- [Configuration and State Management](#page-config-and-state)
- [Extensibility and Customization](#page-extending-rice)
- [Build, Installation, and Development Workflow](#page-build-and-install)
- [External Command Execution and Notifications](#page-command-execution)

---

<a id="page-intro"></a>

## Project Overview

**Related Files**:
- `README.md`
- `Cargo.toml`
- `src/main.rs`

**Related Pages**:
- [Architecture Overview](#page-arch-overview)
- [CLI Usage and Hyprland Integration](#page-cli-usage)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/Cody-will/rice/blob/master/README.md)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/cli.rs](https://github.com/Cody-will/rice/blob/master/src/cli.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/error.rs](https://github.com/Cody-will/rice/blob/master/src/error.rs)
</details>

# Project Overview

The `rice` project is a small Rust CLI designed to coordinate wallpaper management, color theming, bar restarts, and session startup for a Hyprland desktop environment. It centralizes logic that would otherwise live in multiple shell scripts, providing a single binary that Hyprland keybinds can call to manipulate wallpapers, theme generation via `wallust`, the Waybar bar, and session applications.  
Sources: [README.md:1-24]()

This overview describes the high-level architecture, the main CLI entrypoints, configuration and state handling, and the subsystems for wallpaper control, theme/bar management, session startup, filesystem paths, notifications, and command execution as implemented in the codebase.  
Sources: [README.md:1-24](), [src/main.rs:1-27](), [src/cli.rs:1-34]()

---

## High-Level Architecture

`rice` is structured as a single binary with subcommands for wall, bar, and session actions. The binary is invoked by Hyprland keybinds or startup hooks; it then reads configuration and state from XDG-compliant locations, performs the requested action (e.g., change wallpaper, restart the bar, start a session), and persists updated state.  
Sources: [README.md:1-24](), [src/main.rs:1-27](), [src/config.rs:1-39](), [src/state.rs:1-52](), [src/paths.rs:1-69]()

### Top-Level Components

The primary modules and their responsibilities are:

| Component      | Responsibility                                                                 |
|----------------|---------------------------------------------------------------------------------|
| `main`         | CLI wiring and dispatch to subcommands                                          |
| `cli`          | CLI structure and subcommand definitions (`wall`, `bar`, `session`)            |
| `config`       | Load and parse `config.toml`, provide configuration defaults and helpers        |
| `paths`        | Resolve XDG-compliant config/state directories and files, expand `~`            |
| `wall`         | Wallpaper listing, next/prev/start logic, backend selection, state updates      |
| `wall::backend`| Backend-specific wallpaper application logic (`hyprpaper`, `swww`, `none`)      |
| `theme`        | Theme application via external command (default: `wallust`) and bar restart     |
| `bar`          | Restart bar process (default: `waybar`)                                         |
| `session`      | Start session applications and then start wallpaper/theme                       |
| `state`        | Load/save JSON state for current wallpaper and backend                          |
| `cmd`          | Run external commands with error handling                                       |
| `notifications`| Success and error desktop notifications via `notify_rust`                      |
| `error`        | Type alias for `anyhow::Result`                                                 |

Sources: [src/main.rs:1-27](), [src/cli.rs:1-34](), [src/config.rs:1-39](), [src/paths.rs:1-69](), [src/wall/mod.rs:1-88](), [src/wall/backend.rs:1-29](), [src/theme.rs:1-45](), [src/bar.rs:1-27](), [src/session.rs:1-29](), [src/state.rs:1-52](), [src/cmd.rs:1-16](), [src/notifications.rs:1-40](), [README.md:1-65]()

### Architecture Diagram

```mermaid
graph TD
  Main["main.rs<br/>entrypoint"]
  Cli["cli.rs<br/>CLI parsing"]
  Config["config.rs<br/>Config"]
  Paths["paths.rs<br/>XDG paths"]
  State["state.rs<br/>State"]
  Wall["wall/mod.rs<br/>wall logic"]
  Backend["wall/backend.rs<br/>backends"]
  Theme["theme.rs<br/>theme apply"]
  Bar["bar.rs<br/>bar restart"]
  Session["session.rs<br/>session"]
  Cmd["cmd.rs<br/>cmd run"]
  Notifs["notifications.rs<br/>notify"]
  Readme["README.md<br/>usage"]

  Main --> Cli
  Main --> Wall
  Main --> Bar
  Main --> Session
  Main --> Config

  Config --> Paths
  Wall --> Config
  Wall --> State
  Wall --> Backend
  Wall --> Theme
  Wall --> Notifs
  Wall --> Cmd

  Backend --> Cmd

  Theme --> Paths
  Theme --> Cmd
  Theme --> Bar

  Bar --> Cmd

  Session --> Config
  Session --> Wall
  Session --> Cmd

  State --> Paths

  Readme --> Main
```

This diagram shows how `main` and `cli` route commands to feature modules which in turn rely on configuration, paths, state, and command execution utilities.  
Sources: [src/main.rs:1-27](), [src/cli.rs:1-34](), [src/config.rs:1-39](), [src/paths.rs:1-69](), [src/wall/mod.rs:1-88](), [src/wall/backend.rs:1-29](), [src/theme.rs:1-45](), [src/bar.rs:1-27](), [src/session.rs:1-29](), [src/state.rs:1-52](), [src/cmd.rs:1-16](), [src/notifications.rs:1-40](), [README.md:1-65]()

---

## Command-Line Interface

Sources: [src/main.rs:1-27](), [src/cli.rs:1-34](), [README.md:7-28]()

The CLI is defined using `clap::Parser` and exposes three top-level subcommands: `wall`, `bar`, and `session`. Each has its own sub-actions.

### CLI Structure

```rust
#[derive(Parser)]
#[command(name = "rice", about = "Hyprland helpers")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Command,
}

#[derive(Subcommand)]
pub enum Command {
    Wall {
        #[command(subcommand)]
        action: WallAction,
    },
    Bar {
        #[command(subcommand)]
        action: BarAction,
    },
    Session {
        #[command(subcommand)]
        action: SessionAction,
    },
}
```

Sources: [src/cli.rs:1-21]()

Sub-actions:

```rust
#[derive(Subcommand)]
pub enum WallAction {
    Next,
    Prev,
    Start,
}

#[derive(Subcommand)]
pub enum BarAction {
    Restart,
}

#[derive(Subcommand)]
pub enum SessionAction {
    Start,
}
```

Sources: [src/cli.rs:23-34]()

### Command Dispatch

`main` parses the CLI and dispatches to the appropriate module functions:

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

Sources: [src/main.rs:9-27]()

### CLI Flow Diagram

```mermaid
graph TD
  Entry["User runs<br/>rice ..."]
  Parse["Cli::parse()"]
  CmdWall["Command::Wall"]
  CmdBar["Command::Bar"]
  CmdSession["Command::Session"]
  WallNext["wall::next()"]
  WallPrev["wall::prev()"]
  WallStart["wall::start()"]
  BarRestart["bar::restart()"]
  SessStart["session::start()"]

  Entry --> Parse
  Parse --> CmdWall
  Parse --> CmdBar
  Parse --> CmdSession

  CmdWall --> WallNext
  CmdWall --> WallPrev
  CmdWall --> WallStart

  CmdBar --> BarRestart

  CmdSession --> SessStart
```

This diagram shows how CLI input is parsed into subcommands and actions and then mapped to function calls.  
Sources: [src/main.rs:9-27](), [src/cli.rs:1-34]()

### Exposed User Commands

From the README, the available commands and typical Hyprland bindings are:

```text
rice wall next
rice wall prev
rice wall start
rice wall backend toggle

rice bar restart
rice session start
```

And example Hyprland Lua bindings:

```lua
hl.bind(mainMod .. " + W",         hl.dsp.exec_cmd(rice .. " wall next"))
hl.bind(mainMod .. " + SHIFT + W", hl.dsp.exec_cmd(rice .. " wall prev"))
hl.bind(mainMod .. " + O",         hl.dsp.exec_cmd(rice .. " wall backend toggle"))
hl.bind(mainMod .. " + R",         hl.dsp.exec_cmd(rice .. " bar restart"))

hl.on("hyprland.start", function()
  hl.exec_cmd(rice .. " session start")
end)
```

Sources: [README.md:7-12](), [README.md:40-56]()

Note: `wall backend toggle` is mentioned in the README and has a stub `toggle` function in `wall/backend.rs`, but there is no corresponding CLI variant wired in `cli.rs` or `main.rs`.  
Sources: [README.md:7-12](), [src/wall/backend.rs:21-29](), [src/cli.rs:23-29](), [src/main.rs:9-22]()

---

## Configuration System

Sources: [src/config.rs:1-47](), [src/paths.rs:1-69](), [README.md:30-39]()

### Config File Location and Defaults

Configuration lives at `~/.config/rice/config.toml`, derived using XDG directories via `directories::ProjectDirs`. On first run, if the file does not exist, `rice` writes a built-in default from `examples/config.toml`.  
Sources: [src/paths.rs:19-30](), [src/paths.rs:36-43](), [src/config.rs:7-15](), [src/config.rs:19-33](), [README.md:30-39]()

```rust
const DEFAULT: &str = include_str!("../examples/config.toml");

pub fn load() -> Result<Config> {
    let path = paths::config_file()?;

    if !path.exists() {
        let parent = path.parent().context("Config path has no parent")?;
        paths::ensure_dir(parent)?;
        std::fs::write(&path, DEFAULT)
            .with_context(|| format!("failed to write {}", path.display()))?;
    }

    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let mut cfg: Config = toml::from_str::<Config>(&raw)
        .with_context(|| format!("failed to parse {}", path.display()))?;

    cfg.wallpaper_dir = paths::expand_tilde(&cfg.wallpaper_dir);

    Ok(cfg)
}
```

Sources: [src/config.rs:7-15](), [src/config.rs:19-36]()

The README illustrates a representative `config.toml`:

```toml
wallpaper_dir = "~/Pictures/walls"
backend = "swww"          # swww | hyprpaper | mpvpaper | none
sort = "name"             # name | mtime | random
extensions = ["jpg", "jpeg", "png", "webp"]

[theme]
enable = true
command = "wallust"
args = []

[bar]
restart_on_theme = true
command = "waybar"

[session]
exec = [
  "waybar",
  "swaync",
]
```

Sources: [README.md:30-49]()

### Config Structure

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:21-30]()

Config fields are:

| Field            | Type              | Description                                        |
|------------------|-------------------|----------------------------------------------------|
| `wallpaper_dir`  | `PathBuf`         | Directory containing wallpapers                    |
| `backend`        | `String`          | Wallpaper backend name (`swww`, `hyprpaper`, etc.) |
| `sort`           | `String`          | Sorting strategy (e.g., `"name"`)                  |
| `extensions`     | `Vec<String>`     | Allowed wallpaper file extensions                  |
| `theme`          | `Theme`           | Theme configuration (see Theme section)            |
| `bar`            | `Bar`             | Bar configuration (see Bar section)                |
| `session`        | `Session`         | Session processes to start                         |
| `notifications`  | `Notifications`   | Notification behavior flags                        |

Sources: [src/config.rs:21-30](), [src/theme.rs:7-19](), [src/bar.rs:5-14](), [src/session.rs:5-15](), [src/notifications.rs:5-15]()

Helper method for image extension filtering:

```rust
pub fn is_valid_img(&self, img_ext: &str) -> bool {
    self.extensions.contains(&img_ext.to_string())
}
```

Sources: [src/config.rs:38-40]()

---

## Filesystem Paths and State

Sources: [src/paths.rs:1-69](), [src/state.rs:1-52](), [README.md:51-57]()

### XDG Project Directories

`paths.rs` determines XDG-based directories for configuration and cache:

```rust
pub fn project_dirs() -> Result<ProjectDirs> {
    ProjectDirs::from("", "", "rice").context("could not determine XDG dirs for rice")
}

/// `~/.config/rice`
pub fn config_dir() -> Result<PathBuf> {
    Ok(project_dirs()?.config_dir().to_path_buf())
}

/// `~/.cache/rice`
pub fn cache_dir() -> Result<PathBuf> {
    Ok(project_dirs()?.cache_dir().to_path_buf())
}
```

Sources: [src/paths.rs:13-24]()

File paths:

```rust
/// `~/.config/rice/config.toml`
pub fn config_file() -> Result<PathBuf> {
    Ok(config_dir()?.join("config.toml"))
}

/// `~/.cache/rice/state.json`
pub fn state_file() -> Result<PathBuf> {
    Ok(cache_dir()?.join("state.json"))
}
```

Sources: [src/paths.rs:26-35](), [README.md:51-54]()

Directory creation helper:

```rust
pub fn ensure_dir(path: &Path) -> Result<()> {
    std::fs::create_dir_all(path)
        .with_context(|| format!("failed to create {}", path.display()))
}
```

Sources: [src/paths.rs:37-43]()

### Tilde Expansion

`expand_tilde` replaces leading `~` with the user’s home directory:

```rust
pub fn expand_tilde(path: &Path) -> PathBuf {
    let raw = path.to_string_lossy();

    if raw == "~" {
        return home_dir().unwrap_or_else(|| PathBuf::from(raw.as_ref()));
    }

    if let Some(rest) = raw.strip_prefix("~/") {
        let mut home = home_dir().unwrap_or_else(|| PathBuf::from("~"));
        home.push(rest);
        return home;
    }

    path.to_path_buf()
}
```

Sources: [src/paths.rs:45-69]()

### State Persistence

State is stored as pretty-printed JSON at `~/.cache/rice/state.json` and tracks the last wallpaper path and backend used.  
Sources: [src/paths.rs:31-35](), [src/state.rs:1-52](), [README.md:51-54]()

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:7-14]()

Loading state:

```rust
pub fn load() -> Result<State> {
    let path = paths::state_file()?;

    if !path.exists() {
        return Ok(State::default());  
    }
    
    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let state = serde_json::from_str(&raw)
        .with_context(|| format!("failed for parse {}", path.display()))?;

    Ok(state)
}
```

Sources: [src/state.rs:21-38]()

Saving state:

```rust
pub fn save(&self) -> Result<()> {
    let path = paths::state_file()?;
    let parent = path.parent().context("Path does not have a parent")?;
    
    paths::ensure_dir(parent)?;

    let json = serde_json::to_string_pretty(self).context("failed to serialize state")?;
    
    std::fs::write(&path, json)
        .with_context(|| format!("failed to write {}", path.display()))?;

    Ok(())
}
```

Sources: [src/state.rs:41-52]()

### Paths & State Interaction Diagram

```mermaid
graph TD
  ConfigLoad["Config::load()"]
  PathsConfig["paths::config_file()"]
  PathsState["paths::state_file()"]
  StateLoad["State::load()"]
  StateSave["State::save()"]
  EnsureDir["paths::ensure_dir()"]
  ExpandTilde["paths::expand_tilde()"]

  ConfigLoad --> PathsConfig
  ConfigLoad --> ExpandTilde

  StateLoad --> PathsState

  StateSave --> PathsState
  StateSave --> EnsureDir
```

This diagram highlights how configuration and state rely on shared path utilities.  
Sources: [src/config.rs:7-15](), [src/config.rs:19-36](), [src/state.rs:21-52](), [src/paths.rs:19-43]()

---

## Wallpaper Management (`wall`)

Sources: [src/wall/mod.rs:1-88](), [src/wall/backend.rs:1-29](), [src/config.rs:21-40](), [src/state.rs:7-52](), [src/theme.rs:21-45](), [src/notifications.rs:21-40]()

The `wall` module handles listing wallpapers, moving to the next/previous image, and starting with the last-used wallpaper. It also coordinates backend invocation, theme application, state persistence, and success notifications.

### Image Listing and Filtering

`list_images` scans the configured wallpaper directory, filters files by allowed extensions, and optionally sorts them:

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
    Ok(images)
}
```

Sources: [src/wall/mod.rs:53-74](), [src/config.rs:21-40]()

Behavior:

- Reads directory from `cfg.wallpaper_dir`.
- Filters entries to files whose extension (lowercased) is in `cfg.extensions`.
- If no images are found, returns an error.
- If `cfg.sort == "name"`, sorts the resulting list lexicographically. Other sort modes (e.g., `mtime`, `random`) are mentioned in README but not implemented in this function.  
Sources: [src/wall/mod.rs:53-74](), [README.md:32-35]()

### Wallpaper Stepping (Next/Prev)

Navigation is implemented by `step`, used by `next` and `prev`:

```rust
fn step(delta: isize) -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;
    let n = images.len() as isize;

    let idx = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().position(|p| p == cur))
        .unwrap_or(0) as isize;

    let next = (idx + delta).rem_euclid(n) as usize;
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str());

    backend::set(&images[next], backend)?;
    theme::apply(&images[next], &cfg)?;
    state.wallpaper = Some(images[next].clone());
    state.backend = Some(backend.to_string());
    state.save()?;
    notification_success("Success", "Wallpaper and colors saved and set");
    println!("{}", images[next].display());
    Ok(())
}

pub fn next() -> Result<()> {
    step(1) 
}

pub fn prev() -> Result<()> {
    step(-1) 
}
```

Sources: [src/wall/mod.rs:76-88](), [src/wall/mod.rs:1-15]()

Key behaviors:

- Loads config and state.
- Computes current index from `state.wallpaper` if it matches a listed image; otherwise uses index `0`.
- Computes next index with wrapping via `rem_euclid`.
- Determines backend from `state.backend` or falls back to `cfg.backend`.
- Calls `backend::set` to apply the wallpaper.
- Calls `theme::apply` to update theme/colors.
- Updates state with new wallpaper and backend and saves it.
- Sends a success notification and prints the chosen path to stdout.  
Sources: [src/wall/mod.rs:76-88](), [src/wall/backend.rs:1-23](), [src/theme.rs:21-45](), [src/state.rs:7-52](), [src/notifications.rs:21-31]()

### Start with Last or First Wallpaper

`start` restores the last wallpaper if still available, otherwise uses the first in the directory:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:17-51]()

### Wallpaper Backend Selection

`wall::backend` abstracts over different wallpaper backends:

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:5-19]()

Behavior:

- Converts the wallpaper path to a UTF-8 string.
- For `"hyprpaper"`, runs `hyprctl hyprpaper wallpaper "eDP-1, <path>"`.
- For `"swww"`, runs `swww img <path>`.
- For `"none"`, does nothing.
- For any other backend, bails with an unknown backend error.  
Sources: [src/wall/backend.rs:5-19](), [src/cmd.rs:1-16]()

There is a stub for toggling backends:

```rust
pub fn toggle(state: &State, cfg: &Config) -> Result<()> {
    Ok(())
}
```

But it currently has no implementation and is not invoked from the CLI.  
Sources: [src/wall/backend.rs:21-29](), [src/cli.rs:23-29](), [README.md:7-12]()

### Wallpaper Flow Diagram

```mermaid
graph TD
  WallNext["wall::next()"]
  WallPrev["wall::prev()"]
  WallStart["wall::start()"]
  LoadCfg["Config::load()"]
  LoadState["State::load()"]
  ListImgs["list_images()"]
  ComputeIdx["compute index"]
  ChoosePath["choose image"]
  BackendSet["backend::set()"]
  ThemeApply["theme::apply()"]
  UpdateState["update State"]
  SaveState["State::save()"]
  Notify["notification_success()"]

  WallNext --> LoadCfg
  WallNext --> LoadState
  WallNext --> ListImgs
  WallPrev --> LoadCfg
  WallPrev --> LoadState
  WallPrev --> ListImgs

  WallStart --> LoadCfg
  WallStart --> LoadState
  WallStart --> ListImgs

  ListImgs --> ComputeIdx
  ComputeIdx --> ChoosePath
  WallStart --> ChoosePath

  ChoosePath --> BackendSet
  ChoosePath --> ThemeApply
  ChoosePath --> UpdateState

  UpdateState --> SaveState
  SaveState --> Notify
```

This diagram summarizes the end-to-end flow for wallpaper operations.  
Sources: [src/wall/mod.rs:17-51](), [src/wall/mod.rs:53-88](), [src/wall/backend.rs:5-19](), [src/theme.rs:21-45](), [src/state.rs:21-52](), [src/notifications.rs:21-31]()

---

## Theme and Bar Management

Sources: [src/theme.rs:1-45](), [src/bar.rs:1-27](), [src/config.rs:21-30](), [README.md:30-49]()

### Theme Configuration and Defaults

Theme configuration is represented by `Theme`:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Theme {
    enable: bool,
    command: String,
    args: Option<Vec<String>>
}

impl Default for Theme {
    fn default() -> Self {
        Self {
            enable: true,
            command: "wallust".into(),
            args: None,
        }
    }
}
```

Sources: [src/theme.rs:7-19]()

Fields:

| Field     | Type              | Default       | Description                               |
|-----------|-------------------|---------------|-------------------------------------------|
| `enable`  | `bool`            | `true`        | Whether theming is applied at all         |
| `command` | `String`          | `"wallust"`   | Theme generator command to run            |
| `args`    | `Option<Vec<String>>` | `None`   | Extra arguments for the theme command     |

Sources: [src/theme.rs:7-19](), [README.md:36-41]()

### Applying Theme

`theme::apply` is called after setting a wallpaper:

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Sources: [src/theme.rs:21-45]()

Behavior:

- If `cfg.theme.enable` is false, does nothing.
- Expands `~` in the wallpaper path.
- Assembles arguments: starts with `"run"` and the image path, then appends any extra theme args.
- Runs the configured theme command with these arguments.
- If `cfg.bar.restart_on_theme` is true, restarts the bar afterward via `bar::restart`.  
Sources: [src/theme.rs:21-45](), [src/bar.rs:15-27](), [src/config.rs:21-30]()

### Bar Configuration and Restart

Bar configuration:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}

impl Default for Bar {
    fn default() -> Self {
        Self {
            restart_on_theme: true,
            command: "waybar".into(),
        }
    } 
}
```

Sources: [src/bar.rs:5-16]()

Restart behavior:

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:18-27]()

The bar restart function:

- Kills existing bar processes using `pkill <bar_command>`.
- Spawns a new bar process with `std::process::Command`.
- Is typically triggered by `theme::apply` when `restart_on_theme` is true.  
Sources: [src/bar.rs:18-27](), [src/theme.rs:21-45]()

### Theme & Bar Interaction Diagram

```mermaid
graph TD
  WallCall["wall::*"]
  ThemeApply["theme::apply()"]
  ExpandTilde["paths::expand_tilde()"]
  BuildArgs["build args"]
  CmdRun["cmd::run(theme)"]
  CheckBar["cfg.bar.restart_on_theme"]
  BarRestart["bar::restart()"]
  KillBar["pkill bar"]
  SpawnBar["spawn bar cmd"]

  WallCall --> ThemeApply
  ThemeApply --> ExpandTilde
  ThemeApply --> BuildArgs
  BuildArgs --> CmdRun
  ThemeApply --> CheckBar
  CheckBar --> BarRestart
  BarRestart --> KillBar
  BarRestart --> SpawnBar
```

This diagram shows how wallpaper operations drive theme application and optional bar restarts.  
Sources: [src/wall/mod.rs:76-88](), [src/wall/mod.rs:17-51](), [src/theme.rs:21-45](), [src/bar.rs:18-27](), [src/paths.rs:45-69](), [src/cmd.rs:1-16]()

---

## Session Startup

Sources: [src/session.rs:1-29](), [src/config.rs:21-30](), [README.md:14-24]()

The session module is responsible for starting a set of configured applications and then initializing wallpaper and theme.

### Session Configuration

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}

impl Default for Session {
    fn default() -> Self {
        Self {
            exec: vec!["waybar".into(), "swaync".into(), "discord".into()],
        }
    }
}
```

Sources: [src/session.rs:5-15]()

The README shows a sample `[session]` section:

```toml
[session]
exec = [
  "waybar",
  "swaync",
]
```

Sources: [README.md:45-49]()

### Session Start Logic

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:17-29]()

Behavior:

- Loads configuration.
- Iterates over `cfg.session.exec` and spawns each command as a new process.
- After starting all session applications, calls `wall::start()` to apply wallpaper and theme.  
Sources: [src/session.rs:17-29](), [src/wall/mod.rs:17-51]()

The README suggests running `rice session start` on Hyprland start:

```lua
hl.on("hyprland.start", function()
  hl.exec_cmd(rice .. " session start")
end)
```

Sources: [README.md:52-56]()

### Session Flow Diagram

```mermaid
graph TD
  HyprStart["Hyprland<br/>start hook"]
  CliSession["rice session start"]
  SessStart["session::start()"]
  LoadCfg["Config::load()"]
  LoopExec["for each exec"]
  SpawnApp["spawn process"]
  WallStart["wall::start()"]

  HyprStart --> CliSession
  CliSession --> SessStart
  SessStart --> LoadCfg
  SessStart --> LoopExec
  LoopExec --> SpawnApp
  SessStart --> WallStart
```

This diagram illustrates session startup from Hyprland through to wallpaper/theme initialization.  
Sources: [README.md:52-56](), [src/main.rs:21-27](), [src/session.rs:17-29](), [src/wall/mod.rs:17-51](), [src/config.rs:19-36]()

---

## Notifications

Sources: [src/notifications.rs:1-40](), [src/wall/mod.rs:76-88](), [src/wall/mod.rs:17-51](), [src/config.rs:21-30]()

Notifications are implemented via `notify_rust::Notification`. A configuration struct controls whether notifications should be shown, but the current success/error helpers do not consult this configuration.

### Notifications Configuration

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}

impl Default for Notifications {
    fn default() -> Self {
        Self {
            on_success: false,
            on_error: true,
        }
    }
}
```

Sources: [src/notifications.rs:5-17](), [src/config.rs:21-30]()

### Notification Helpers

Success notification:

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:21-32]()

Error notification:

```rust
pub fn notification_error(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("dialog-error")
        .hint(Hint::Category("transfer.error".to_string()))
        .urgency(Urgency::Critical)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:34-40]()

`notification_success` is used in wallpaper operations:

- After stepping wallpapers in `step`.
- After starting in `start`.  
Sources: [src/wall/mod.rs:76-88](), [src/wall/mod.rs:17-51]()

---

## Command Execution Utility

Sources: [src/cmd.rs:1-16](), [src/wall/backend.rs:5-19](), [src/theme.rs:21-45](), [src/bar.rs:18-27]()

The `cmd` module standardizes running external commands and error handling.

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:1-16]()

This is used by:

- `wall::backend::set` to run wallpaper backends.
- `theme::apply` to run the theme command.
- `bar::restart` to run `pkill`.  
Sources: [src/wall/backend.rs:5-19](), [src/theme.rs:21-45](), [src/bar.rs:18-27]()

---

## Key Data Structures Summary

| Struct         | File              | Purpose                                         |
|----------------|-------------------|-------------------------------------------------|
| `Cli`          | `src/cli.rs`      | Top-level CLI parser                            |
| `Command`      | `src/cli.rs`      | Enum of `Wall`, `Bar`, `Session` commands       |
| `WallAction`   | `src/cli.rs`      | Wallpaper actions (`Next`, `Prev`, `Start`)     |
| `BarAction`    | `src/cli.rs`      | Bar actions (`Restart`)                         |
| `SessionAction`| `src/cli.rs`      | Session actions (`Start`)                       |
| `Config`       | `src/config.rs`   | Global configuration loaded from TOML           |
| `Theme`        | `src/theme.rs`    | Theme-related config & defaults                 |
| `Bar`          | `src/bar.rs`      | Bar-related config & defaults                   |
| `Session`      | `src/session.rs`  | Session exec commands & defaults                |
| `Notifications`| `src/notifications.rs` | Notification config & defaults             |
| `State`        | `src/state.rs`    | Persisted current wallpaper/backend             |

Sources: [src/cli.rs:1-34](), [src/config.rs:21-30](), [src/theme.rs:7-19](), [src/bar.rs:5-16](), [src/session.rs:5-15](), [src/notifications.rs:5-17](), [src/state.rs:7-14]()

---

## Conclusion

`rice` provides a focused orchestration layer for Hyprland setups, unifying wallpaper cycling, theming, bar restarts, and session startup behind a simple CLI. The design centers on a small set of modules: CLI dispatch (`main`, `cli`), configuration and state (`config`, `paths`, `state`), and feature modules (`wall`, `theme`, `bar`, `session`) that interact primarily via clearly defined structs and helper utilities (`cmd`, `notifications`). This structure makes it straightforward to hook `rice` into Hyprland keybindings and startup hooks and to adjust behavior via a single XDG-configured `config.toml`.  
Sources: [README.md:1-28](), [src/main.rs:1-27](), [src/config.rs:1-40](), [src/wall/mod.rs:1-88](), [src/theme.rs:7-45](), [src/bar.rs:5-27](), [src/session.rs:5-29](), [src/state.rs:7-52](), [src/paths.rs:13-69]()

---

<a id="page-cli-usage"></a>

## CLI Usage and Hyprland Integration

**Related Files**:
- `README.md`
- `src/cli.rs`
- `src/main.rs`

**Related Pages**:
- [Wallpaper Management and Backends](#page-wall-management)
- [Session Startup Workflow](#page-session-startup)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/Cody-will/rice/blob/master/README.md)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/cli.rs](https://github.com/Cody-will/rice/blob/master/src/cli.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
</details>

# CLI Usage and Hyprland Integration

The `rice` project provides a small Rust CLI to orchestrate wallpapers, color theming, the bar, and session startup for a Hyprland desktop. Hyprland keybinds call the `rice` binary, which in turn coordinates `wallust`, `waybar`, and wallpaper backends such as `swww` or `hyprpaper`. Logic that would otherwise be spread across multiple shell scripts is centralized in this CLI.  
Sources: [README.md:1-15]()

This page describes how the CLI is structured, which commands are available, and how it integrates with Hyprland through keybindings and startup hooks. It also documents the flow from CLI invocation down to configuration loading, state management, external command execution, and feedback via notifications.  
Sources: [README.md:17-46](), [src/main.rs:1-28](), [src/cli.rs:1-40]()

---

## High-Level Architecture

At a high level, Hyprland keybindings invoke the `rice` binary with subcommands that manage wallpaper selection, bar restart, and session startup. The binary parses CLI arguments with `clap`, loads configuration from `~/.config/rice/config.toml`, interacts with cached state in `~/.cache/rice/state.json`, and delegates to modules for wall, bar, theme, session, and notifications.  
Sources: [README.md:1-15](), [README.md:47-72](), [src/main.rs:1-28](), [src/config.rs:1-40](), [src/state.rs:1-47]()

```mermaid
graph TD
  A["Hyprland keys"] --> B["rice CLI"]
  B["rice CLI"] --> C["clap parse"]
  C["clap parse"] --> D["Command enum"]
  D["Command enum"] --> E["Wall module"]
  D["Command enum"] --> F["Bar module"]
  D["Command enum"] --> G["Session module"]
  E["Wall module"] --> H["Config.load"]
  E["Wall module"] --> I["State.load"]
  E["Wall module"] --> J["Backend.set"]
  E["Wall module"] --> K["Theme.apply"]
  F["Bar module"] --> H["Config.load"]
  G["Session module"] --> H["Config.load"]
  G["Session module"] --> L["spawn apps"]
  H["Config.load"] --> M["config.toml"]
  I["State.load"] --> N["state.json"]
  K["Theme.apply"] --> O["wallust cmd"]
  F["Bar module"] --> P["waybar cmd"]
```

Sources: [README.md:17-46](), [src/main.rs:1-28](), [src/cli.rs:1-40](), [src/wall/mod.rs:1-88](), [src/wall/backend.rs:1-24](), [src/theme.rs:1-40](), [src/session.rs:1-31](), [src/bar.rs:1-29](), [src/config.rs:1-40](), [src/state.rs:1-47](), [src/cmd.rs:1-17]()

### Key Responsibilities by Module

| Module            | Responsibility                                                                  |
|-------------------|----------------------------------------------------------------------------------|
| `main.rs`         | Entry point, top-level command dispatch via `Cli::parse()`                      |
| `cli.rs`          | CLI definition using `clap`, including subcommands and actions                  |
| `wall/mod.rs`     | Wallpaper listing, next/prev/start behavior, state updates, theme application   |
| `wall/backend.rs` | Backend-specific wallpaper setting (`swww`, `hyprpaper`, `none`)                |
| `bar.rs`          | Bar restart logic using configured bar command                                  |
| `session.rs`      | Session startup commands and initial wallpaper start                            |
| `config.rs`       | Configuration loading, default config creation, tilde-expansion, validation     |
| `paths.rs`        | XDG-aware locations for config and cache, tilde expansion helper                |
| `state.rs`        | Persistent cached state of current wallpaper and backend                        |
| `theme.rs`        | Theming via `wallust`-style command and optional bar restart                    |
| `notifications.rs`| Notification configuration and success/error notification helpers               |
| `cmd.rs`          | Helper for running external commands with error handling                        |

Sources: [src/main.rs](), [src/cli.rs](), [src/wall/mod.rs](), [src/wall/backend.rs](), [src/bar.rs](), [src/session.rs](), [src/config.rs](), [src/paths.rs](), [src/state.rs](), [src/theme.rs](), [src/notifications.rs](), [src/cmd.rs]()

---

## CLI Surface and Subcommand Model

Sources: [src/cli.rs:1-40](), [src/main.rs:1-28](), [README.md:17-35]()

### Top-Level Commands

The CLI is built with `clap` and uses a `Cli` struct with a single `command` field of enum type `Command`. There are three top-level subcommands: `wall`, `bar`, and `session`.  
Sources: [src/cli.rs:1-26]()

```rust
// src/cli.rs
#[derive(Parser)]
#[command(name = "rice", about = "Hyprland helpers")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Command,
}

#[derive(Subcommand)]
pub enum Command {
    Wall {
        #[command(subcommand)]
        action: WallAction,
    },
    Bar {
        #[command(subcommand)]
        action: BarAction,
    },
    Session {
        #[command(subcommand)]
        action: SessionAction,
    },
}
```

Sources: [src/cli.rs:1-24]()

The README documents user-facing commands that correspond directly to these subcommands and actions:

```text
rice wall next
rice wall prev
rice wall start
rice wall backend toggle

rice bar restart
rice session start
```

Sources: [README.md:17-28]()

### Wall Subcommands

The `WallAction` enum defines the available wallpaper actions. In `main.rs`, each variant is mapped to a corresponding function in `wall::`.  
Sources: [src/cli.rs:26-40](), [src/main.rs:13-20]()

```rust
#[derive(Subcommand)]
pub enum WallAction {
    Next,
    Prev,
    Start,
}
```

Sources: [src/cli.rs:26-31]()

In `main.rs`, dispatch is as follows:

```rust
match Cli::parse().command {
    Command::Wall { action } => match action {
        WallAction::Next => wall::next()?,
        WallAction::Prev => wall::prev()?,
        WallAction::Start => wall::start()?,
    },
    // ...
}
```

Sources: [src/main.rs:13-19]()

The README additionally documents `rice wall backend toggle`, but there is no corresponding `WallAction` variant or implementation in the current CLI definition.  
Sources: [README.md:17-24](), [src/cli.rs:26-31]()

### Bar and Session Subcommands

The bar and session subcommand enums map each action to a single function.  
Sources: [src/cli.rs:33-40](), [src/main.rs:19-26]()

```rust
#[derive(Subcommand)]
pub enum BarAction {
    Restart,
}

#[derive(Subcommand)]
pub enum SessionAction {
    Start,
}
```

Sources: [src/cli.rs:33-40]()

Dispatch in `main.rs`:

```rust
Command::Bar { action } => match action {
    BarAction::Restart => bar::restart(&Config::load()?)?, 
},
Command::Session { action } => match action {
    SessionAction::Start => session::start()?,
}
```

Sources: [src/main.rs:19-26]()

### CLI Flow Overview

```mermaid
graph TD
  A["User runs rice"] --> B["Cli::parse()"]
  B["Cli::parse()"] --> C["Command::Wall"]
  B["Cli::parse()"] --> D["Command::Bar"]
  B["Cli::parse()"] --> E["Command::Session"]
  C["Command::Wall"] --> F["WallAction::Next"]
  C["Command::Wall"] --> G["WallAction::Prev"]
  C["Command::Wall"] --> H["WallAction::Start"]
  F["WallAction::Next"] --> I["wall::next()"]
  G["WallAction::Prev"] --> J["wall::prev()"]
  H["WallAction::Start"] --> K["wall::start()"]
  D["Command::Bar"] --> L["BarAction::Restart"]
  L["BarAction::Restart"] --> M["bar::restart()"]
  E["Command::Session"] --> N["SessionAction::Start"]
  N["SessionAction::Start"] --> O["session::start()"]
```

Sources: [src/cli.rs:1-40](), [src/main.rs:7-26]()

---

## Hyprland Integration

Sources: [README.md:37-72]()

### Keybindings

The README demonstrates how to bind Hyprland keys to `rice` commands via a Lua configuration snippet. These bindings connect Hyprland’s key events to specific `rice` CLI calls.  
Sources: [README.md:37-55]()

```lua
local rice = "rice"

hl.bind(mainMod .. " + W",         hl.dsp.exec_cmd(rice .. " wall next"))
hl.bind(mainMod .. " + SHIFT + W", hl.dsp.exec_cmd(rice .. " wall prev"))
hl.bind(mainMod .. " + O",         hl.dsp.exec_cmd(rice .. " wall backend toggle"))
hl.bind(mainMod .. " + R",         hl.dsp.exec_cmd(rice .. " bar restart"))

hl.on("hyprland.start", function()
  hl.exec_cmd(rice .. " session start")
end)
```

Sources: [README.md:37-55]()

The bound commands map to CLI subcommands as follows:

| Hyprland Binding                        | CLI Command              | CLI Handling                                       |
|----------------------------------------|--------------------------|----------------------------------------------------|
| `SUPER + W`                            | `rice wall next`         | `WallAction::Next` → `wall::next()`               |
| `SUPER + SHIFT + W`                    | `rice wall prev`         | `WallAction::Prev` → `wall::prev()`               |
| `SUPER + O`                            | `rice wall backend toggle` | Documented, but no `WallAction` variant present   |
| `SUPER + R`                            | `rice bar restart`       | `BarAction::Restart` → `bar::restart()`           |
| `hyprland.start` event                | `rice session start`     | `SessionAction::Start` → `session::start()`       |

Sources: [README.md:17-24](), [README.md:37-55](), [src/cli.rs:26-40](), [src/main.rs:13-26]()

### Hyprland Startup Hook

On Hyprland start, the Lua snippet calls `rice session start`. The `session::start()` function spawns each configured session command and then calls `wall::start()` to ensure wallpaper and theming are initialized.  
Sources: [README.md:49-55](), [src/session.rs:1-31](), [src/wall/mod.rs:57-88]()

```mermaid
graph TD
  A["Hyprland start"] --> B["hl.on hook"]
  B["hl.on hook"] --> C["rice session start"]
  C["rice session start"] --> D["Cli::parse Session"]
  D["Cli::parse Session"] --> E["session::start()"]
  E["session::start()"] --> F["Config.load()"]
  E["session::start()"] --> G["spawn session apps"]
  E["session::start()"] --> H["wall::start()"]
  H["wall::start()"] --> I["Config.load()"]
  H["wall::start()"] --> J["State.load()"]
  H["wall::start()"] --> K["Backend.set()"]
  H["wall::start()"] --> L["Theme.apply()"]
  H["wall::start()"] --> M["State.save()"]
```

Sources: [README.md:49-55](), [src/main.rs:19-26](), [src/session.rs:13-31](), [src/wall/mod.rs:57-88](), [src/config.rs:21-40](), [src/state.rs:26-47]()

---

## Wallpaper Control Flow (`rice wall ...`)

Sources: [src/wall/mod.rs:1-88](), [src/wall/backend.rs:1-24](), [src/config.rs:1-40](), [src/state.rs:1-47](), [src/theme.rs:1-40]()

### Wallpaper Listing and Selection

The core wallpaper navigation is implemented in the private `step(delta: isize)` function, which is used by `next()` and `prev()`. It loads the configuration, state, lists images in the configured directory, and determines the next index based on delta.  
Sources: [src/wall/mod.rs:25-55]()

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
     Ok(images)
}
```

Sources: [src/wall/mod.rs:31-51]()

Filtering is based on extensions allowed in the configuration (`Config.extensions`) via `cfg.is_valid_img`.  
Sources: [src/config.rs:33-39](), [src/wall/mod.rs:37-40]()

The `step` function computes the next index cyclically using `rem_euclid` and then applies backend and theme actions.  
Sources: [src/wall/mod.rs:25-55]()

```rust
fn step(delta: isize) -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;
    let n = images.len() as isize;

    let idx = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().position(|p| p == cur))
        .unwrap_or(0) as isize;

    let next = (idx + delta).rem_euclid(n) as usize;
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str());

    backend::set(&images[next], backend)?;
    theme::apply(&images[next], &cfg)?;
    state.wallpaper = Some(images[next].clone());
    state.backend = Some(backend.to_string());
    state.save()?;
    notification_success("Success", "Wallpaper and colors saved and set");
    println!("{}", images[next].display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:53-79]()

`next()` and `prev()` are thin wrappers around `step(1)` and `step(-1)` respectively.  
Sources: [src/wall/mod.rs:81-87]()

### Wallpaper Start Behavior

The `start()` function chooses a wallpaper to apply at startup, using existing state if present or falling back to the first image. It also uses the stored backend or the default backend from the config.  
Sources: [src/wall/mod.rs:57-88]()

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:57-88]()

### Backend Integration

The `wall/backend.rs` module translates the selected backend into external commands.  
Sources: [src/wall/backend.rs:1-24]()

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:5-18]()

There is a `toggle` function placeholder that currently returns `Ok(())` and uses `State` and `Config` types, but its logic is not yet implemented.  
Sources: [src/wall/backend.rs:20-24]()

### Wallpaper Change Flow Diagram

```mermaid
graph TD
  A["rice wall next"] --> B["Cli::parse"]
  B["Cli::parse"] --> C["WallAction::Next"]
  C["WallAction::Next"] --> D["wall::next()"]
  D["wall::next()"] --> E["step(1)"]
  E["step(1)"] --> F["Config.load()"]
  E["step(1)"] --> G["State.load()"]
  E["step(1)"] --> H["list_images()"]
  H["list_images()"] --> I["read_dir(wallpaper_dir)"]
  E["step(1)"] --> J["compute next index"]
  E["step(1)"] --> K["Backend.set()"]
  E["step(1)"] --> L["Theme.apply()"]
  E["step(1)"] --> M["State.save()"]
  E["step(1)"] --> N["notification_success()"]
```

Sources: [src/main.rs:13-19](), [src/cli.rs:26-31](), [src/wall/mod.rs:25-79](), [src/wall/backend.rs:5-18](), [src/theme.rs:22-39](), [src/state.rs:26-47](), [src/notifications.rs:19-32]()

---

## Bar Management (`rice bar restart`)

Sources: [src/bar.rs:1-29](), [src/main.rs:19-21](), [src/config.rs:1-40]()

### Configuration and Defaults

The `Bar` struct defines bar-related configuration and defaults.  
Sources: [src/bar.rs:1-18]()

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}

impl Default for Bar {
    fn default() -> Self {
        Self {
            restart_on_theme: true,
            command: "waybar".into(),
        }
    } 
}
```

Sources: [src/bar.rs:1-18]()

This configuration is embedded within the top-level `Config` struct and read from `config.toml`.  
Sources: [src/config.rs:9-18]()

### Restart Logic

The `restart` function kills existing bar instances and spawns a new one using the configured command.  
Sources: [src/bar.rs:20-29]()

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:20-29]()

`main.rs` calls this function when `rice bar restart` is invoked.  
Sources: [src/main.rs:19-21]()

The README also shows this as a Hyprland keybinding: `SUPER + R → rice bar restart`.  
Sources: [README.md:11-14](), [README.md:37-45]()

### Theme-Triggered Bar Restart

When theming is applied, `Theme::apply` checks `cfg.bar.restart_on_theme` and calls `bar::restart` if enabled.  
Sources: [src/theme.rs:22-39]()

```rust
if cfg.bar.restart_on_theme {
    crate::bar::restart(cfg)?;
}
```

Sources: [src/theme.rs:35-37]()

### Bar Flow Diagram

```mermaid
graph TD
  A["rice bar restart"] --> B["Cli::parse"]
  B["Cli::parse"] --> C["BarAction::Restart"]
  C["BarAction::Restart"] --> D["bar::restart()"]
  D["bar::restart()"] --> E["cmd::run(\"pkill\")"]
  D["bar::restart()"] --> F["spawn bar command"]
```

Sources: [src/main.rs:19-21](), [src/cli.rs:33-36](), [src/bar.rs:20-29](), [src/cmd.rs:1-17]()

---

## Session Startup (`rice session start`)

Sources: [src/session.rs:1-31](), [src/main.rs:21-26](), [src/config.rs:9-18]()

### Session Configuration

The `Session` struct describes commands to execute at session start.  
Sources: [src/session.rs:1-15]()

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}

impl Default for Session {
    fn default() -> Self {
        Self {
            exec: vec!["waybar".into(), "swaync".into(), "discord".into()],
        }
    }
}
```

Sources: [src/session.rs:1-15]()

The `Session` struct is part of the top-level `Config` struct.  
Sources: [src/config.rs:9-18]()

The README example config shows how `session.exec` can be overridden in `config.toml`.  
Sources: [README.md:29-44]()

### Execution Flow

`session::start()` loads the config, spawns each command in `cfg.session.exec`, then calls `wall::start()` to ensure wallpaper and theme are set.  
Sources: [src/session.rs:17-31]()

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:17-31]()

This function is triggered by `rice session start` from CLI or via the Hyprland `hyprland.start` hook.  
Sources: [src/main.rs:21-26](), [README.md:49-55]()

---

## Configuration and State in CLI Operations

Sources: [src/config.rs:1-40](), [src/paths.rs:1-59](), [src/state.rs:1-47](), [README.md:29-46]()

### Config File Handling

`Config::load` ensures a config file exists, writing a built-in default if missing, then parses it using `toml`. It also expands `~` in the `wallpaper_dir` field.  
Sources: [src/config.rs:13-40]()

```rust
pub fn load() -> Result.Config> {
    let path = paths::config_file()?;

    if !path.exists() {
        let parent = path.parent().context("Config path has no parent")?;
        paths::ensure_dir(parent)?;
        std::fs::write(&path, DEFAULT)
            .with_context(|| format!("failed to write {}", path.display()))?;
    }

    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let mut cfg: Config = toml::from_str::<Config>(&raw)
        .with_context(|| format!("failed to parse {}", path.display()))?;

    cfg.wallpaper_dir = paths::expand_tilde(&cfg.wallpaper_dir);

    Ok(cfg)
}
```

Sources: [src/config.rs:13-40]()

The README documents the expected config location (`~/.config/rice/config.toml`) and sample options including `wallpaper_dir`, backend, sort mode, extensions, theme, bar, and session.  
Sources: [README.md:29-46]()

`paths.rs` provides helpers for determining config and cache directories with `directories::ProjectDirs`, as well as `expand_tilde`.  
Sources: [src/paths.rs:1-59]()

### State File Handling

The `State` struct stores the last used wallpaper and backend.  
Sources: [src/state.rs:1-20]()

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:7-15]()

`State::load` reads from `~/.cache/rice/state.json` if it exists, otherwise returns a default state.  
Sources: [src/state.rs:22-40]()

`State::save` ensures the containing directory exists and writes pretty-printed JSON.  
Sources: [src/state.rs:42-47]()

The README describes this state file as not meant for manual editing.  
Sources: [README.md:48-51]()

### Config and State Use in CLI Commands

- `wall::step` and `wall::start` both load `Config` and `State`, and update `State` after changing wallpapers.  
  Sources: [src/wall/mod.rs:25-55](), [src/wall/mod.rs:57-88]()
- `session::start` loads `Config` for session commands.  
  Sources: [src/session.rs:17-31]()
- `bar::restart` takes a reference to `Config` for the bar command.  
  Sources: [src/bar.rs:20-29]()
- `theme::apply` uses `Config` for theme and bar settings.  
  Sources: [src/theme.rs:22-39]()

---

## External Commands and Notifications

Sources: [src/cmd.rs:1-17](), [src/theme.rs:22-39](), [src/wall/backend.rs:5-18](), [src/bar.rs:20-29](), [src/notifications.rs:1-40]()

### Command Execution Helper

`cmd::run` is a thin wrapper over `std::process::Command` that executes a binary with arguments and errors if the exit status is non-success.  
Sources: [src/cmd.rs:1-17]()

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:1-17]()

This helper is used for:

- Wallpaper backends (`hyprctl`, `swww`).  
  Sources: [src/wall/backend.rs:5-18]()
- Bar restart (`pkill`).  
  Sources: [src/bar.rs:20-22]()
- Theme application command (e.g. `wallust`).  
  Sources: [src/theme.rs:22-39]()

### Theming and Bar Restart

`Theme::apply` builds a command line starting with `"run"` and the wallpaper path, optionally extended by extra arguments from config, and executes the configured theme command. It may also trigger a bar restart.  
Sources: [src/theme.rs:22-39]()

```rust
let mut args: Vec<String> = vec!["run".into(), img.to_string()];
if let Some(extra) = &cfg.theme.args {
    args.extend(extra.iter().cloned());
}

let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
cmd::run(&cfg.theme.command, &args_ref)?;
if cfg.bar.restart_on_theme {
    crate::bar::restart(cfg)?;
}
```

Sources: [src/theme.rs:28-37]()

### Notifications

The `Notifications` struct configures whether to show notifications on success or error, with defaults enabled for errors and disabled for success.  
Sources: [src/notifications.rs:1-19]()

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}

impl Default for Notifications {
    fn default() -> Self {
        Self {
            on_success: false,
            on_error: true,
        }
    }
}
```

Sources: [src/notifications.rs:1-19]()

However, the current success and error helper functions always show notifications and do not consult the `Notifications` config.  
Sources: [src/notifications.rs:21-40]()

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:21-32]()

`wall::step` and `wall::start` call `notification_success` with different messages.  
Sources: [src/wall/mod.rs:73-79](), [src/wall/mod.rs:81-88]()

---

## Configuration Options Relevant to CLI and Integration

Sources: [src/config.rs:1-40](), [README.md:29-46](), [src/theme.rs:1-21](), [src/bar.rs:1-18](), [src/session.rs:1-15](), [src/notifications.rs:1-19]()

### Config Schema Overview

The top-level `Config` struct aggregates all configuration submodules.  
Sources: [src/config.rs:9-18]()

```rust
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:9-18]()

### Key Fields Table

| Field                      | Type                | Description                                                  | Default (via examples or defaults)                 |
|---------------------------|---------------------|--------------------------------------------------------------|---------------------------------------------------|
| `wallpaper_dir`           | `PathBuf`           | Directory containing wallpapers                              | `~/Pictures/walls` in example config              |
| `backend`                 | `String`            | Wallpaper backend (`swww`, `hyprpaper`, `mpvpaper`, `none`)  | `"swww"` in example config                        |
| `sort`                    | `String`            | Sorting strategy (`name`, `mtime`, `random`)                 | `"name"` in example config; code uses `"name"`    |
| `extensions`              | `Vec<String>`       | Allowed image extensions                                     | `["jpg","jpeg","png","webp"]` in example config   |
| `theme.enable`            | `bool`              | Whether theming is applied                                   | `true` (Theme default)                            |
| `theme.command`           | `String`            | Theming command                                              | `"wallust"` (Theme default)                       |
| `theme.args`              | `Option<Vec<String>>` | Additional theming args                                    | `None` (Theme default)                            |
| `bar.restart_on_theme`    | `bool`              | Restart bar after theming                                   | `true` (Bar default)                              |
| `bar.command`             | `String`            | Bar command to run                                           | `"waybar"` (Bar default)                          |
| `session.exec`            | `Vec<String>`       | Commands to run at session start                             | `["waybar", "swaync", "discord"]` (Session default) |
| `notifications.on_success`| `bool`              | Show notifications on success                               | `false` (Notifications default)                   |
| `notifications.on_error`  | `bool`              | Show notifications on error                                 | `true` (Notifications default)                    |

Sources: [README.md:29-46](), [src/config.rs:9-18](), [src/theme.rs:7-19](), [src/bar.rs:7-18](), [src/session.rs:7-15](), [src/notifications.rs:1-19]()

---

## Summary

`rice` provides a cohesive CLI interface that Hyprland can call via keybindings and startup hooks to manage wallpapers, theming, the bar, and session processes. The CLI is defined with `clap` and routes subcommands to modules that load configuration, consult and update persistent state, invoke external tools (such as wallpaper backends and `waybar`), and display notifications. This centralization of desktop-management logic simplifies Hyprland configuration to a small set of `rice` commands, while `rice` itself handles configuration files, XDG paths, and process orchestration.  
Sources: [README.md:1-15](), [README.md:17-55](), [src/main.rs:1-28](), [src/cli.rs:1-40](), [src/wall/mod.rs:25-88](), [src/wall/backend.rs:5-18](), [src/theme.rs:22-39](), [src/bar.rs:20-29](), [src/session.rs:17-31](), [src/config.rs:9-40](), [src/state.rs:7-47](), [src/cmd.rs:1-17](), [src/notifications.rs:1-32]()

---

<a id="page-arch-overview"></a>

## Architecture Overview

**Related Files**:
- `src/main.rs`
- `src/cli.rs`
- `src/config.rs`
- `src/state.rs`
- `src/wall/mod.rs`
- `src/theme.rs`
- `src/bar.rs`
- `src/session.rs`
- `src/paths.rs`

**Related Pages**:
- [Module Map and Component Relationships](#page-module-map)
- [Configuration and State Management](#page-config-and-state)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/cli.rs](https://github.com/Cody-will/rice/blob/master/src/cli.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/error.rs](https://github.com/Cody-will/rice/blob/master/src/error.rs)
</details>

# Architecture Overview

`rice` is a small Rust CLI that orchestrates wallpaper management, theming, bar restart, and session startup for a Hyprland-based desktop. The binary acts as a central coordinator between configuration/state files and external tools like wallpaper backends, `wallust`, and `waybar`. The architecture is organized into small focused modules for CLI, configuration, filesystem paths, state persistence, wallpapers, theming, bar control, session startup, notifications, and process execution.  
Sources: [src/main.rs](), [src/cli.rs](), [src/config.rs](), [src/wall/mod.rs](), [src/session.rs]()

The system is designed so that Hyprland keybinds call a single `rice` binary with subcommands, which then applies the appropriate side effects (changing wallpapers, updating theme colors, restarting the bar, starting a session) while persisting minimal state (`state.json`) and reading user configuration (`config.toml`).  
Sources: [README.md](), [src/config.rs](), [src/state.rs](), [src/wall/mod.rs]()

---

## Top-Level Architecture

Sources: [src/main.rs](), [src/cli.rs](), [src/config.rs](), [src/session.rs]()

The top-level architecture centers around the `main` entrypoint, which parses CLI arguments and delegates to submodules for each command group (`wall`, `bar`, `session`). Configuration is loaded on demand and shared where needed, while state is loaded and saved by wallpaper-related flows.

### Modules and Their Responsibilities

| Module          | Responsibility                                                                                 |
|-----------------|-----------------------------------------------------------------------------------------------|
| `main`          | Entry point; dispatches parsed CLI commands to the correct module functions                   |
| `cli`           | Defines CLI structure and subcommands using `clap`                                            |
| `config`        | Loads and parses `config.toml`, sets defaults, and normalizes paths                           |
| `paths`         | Abstracts XDG-based config/cache paths and tilde expansion                                    |
| `state`         | Loads/saves `state.json` for wallpaper and backend tracking                                   |
| `wall`          | Lists wallpapers, computes next/prev/start, calls backend and theming, updates state          |
| `wall::backend` | Encapsulates calling external wallpaper backends (e.g. `swww`, `hyprpaper`)                   |
| `theme`         | Applies theme via `wallust` (or other configured command) and optionally restarts the bar     |
| `bar`           | Restarts the system bar (`waybar` by default)                                                 |
| `session`       | Starts configured session processes and triggers wallpaper start                              |
| `notifications` | Sends success/error desktop notifications (currently not wired by config flags)               |
| `cmd`           | Runs external commands and validates exit codes                                               |
| `error`         | Central `Result` alias for `anyhow::Result`                                                   |

Sources: [src/main.rs:1-20](), [src/cli.rs:1-39](), [src/config.rs:1-42](), [src/paths.rs:1-61](), [src/wall/mod.rs](), [src/wall/backend.rs](), [src/theme.rs](), [src/bar.rs](), [src/session.rs](), [src/state.rs](), [src/notifications.rs](), [src/cmd.rs](), [src/error.rs]()

### High-Level Flow Diagram

The following diagram shows the high-level flow from CLI invocation to module execution and interaction with external commands and files.

```mermaid
graph TD
  Cli["CLI (rice)"]
  Main["main.rs"]
  ModWall["wall module"]
  ModBar["bar module"]
  ModSession["session module"]
  ModConfig["config loader"]
  ModState["state store"]
  ModTheme["theme module"]
  ModBackend["wall backend"]
  ModPaths["paths module"]
  ModCmd["cmd runner"]
  CfgFile["config.toml"]
  StateFile["state.json"]
  Tools["External tools"]

  Cli --> Main
  Main --> ModWall
  Main --> ModBar
  Main --> ModSession

  ModWall --> ModConfig
  ModWall --> ModState
  ModWall --> ModBackend
  ModWall --> ModTheme

  ModBar --> ModConfig
  ModSession --> ModConfig
  ModSession --> ModWall

  ModConfig --> ModPaths
  ModState --> ModPaths

  ModTheme --> ModCmd
  ModBar --> ModCmd
  ModBackend --> ModCmd

  ModConfig --> CfgFile
  ModState --> StateFile
  ModCmd --> Tools
```

Sources: [src/main.rs:1-20](), [src/cli.rs:1-39](), [src/config.rs:1-45](), [src/paths.rs:1-61](), [src/wall/mod.rs](), [src/wall/backend.rs:1-22](), [src/theme.rs:1-38](), [src/bar.rs:1-26](), [src/session.rs:1-29](), [src/state.rs:1-59](), [src/cmd.rs:1-15]()

---

## Command-Line Interface and Dispatch

Sources: [src/cli.rs](), [src/main.rs]()

### CLI Structure

The CLI is defined via `clap` with three top-level subcommands: `wall`, `bar`, and `session`. Each has its own sub-actions.

```rust
#[derive(Parser)]
#[command(name = "rice", about = "Hyprland helpers")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Command,
}
```

```rust
#[derive(Subcommand)]
pub enum Command {
    Wall {
        #[command(subcommand)]
        action: WallAction,
    },
    Bar {
        #[command(subcommand)]
        action: BarAction,
    },
    Session {
        #[command(subcommand)]
        action: SessionAction,
    },
}
```

```rust
#[derive(Subcommand)]
pub enum WallAction {
    Next,
    Prev,
    Start,
}
```

```rust
#[derive(Subcommand)]
pub enum BarAction {
    Restart,
}

#[derive(Subcommand)]
pub enum SessionAction {
    Start,
}
```

Sources: [src/cli.rs:1-39]()

### Entry Point and Command Dispatch

The `main` function parses the CLI and calls the appropriate module function:

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

Sources: [src/main.rs:11-23]()

#### CLI Dispatch Flow

```mermaid
graph TD
  User["User runs rice"]
  Clap["Cli::parse()"]
  MatchCmd["match Command"]
  WallNext["wall::next()"]
  WallPrev["wall::prev()"]
  WallStart["wall::start()"]
  BarRestart["bar::restart()"]
  SessStart["session::start()"]

  User --> Clap
  Clap --> MatchCmd

  MatchCmd --> WallNext
  MatchCmd --> WallPrev
  MatchCmd --> WallStart
  MatchCmd --> BarRestart
  MatchCmd --> SessStart
```

Sources: [src/main.rs:11-23](), [src/cli.rs:7-39]()

---

## Configuration and Paths

Sources: [src/config.rs](), [src/paths.rs]()

### Configuration Model (`Config`)

The `Config` struct aggregates user configuration, including wallpaper options, backend, sorting, extensions, theme, bar, session, and notifications:

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:15-23]()

Config values are loaded from `~/.config/rice/config.toml` (or XDG-equivalent) and defaulted using an embedded TOML template when the file does not exist:

```rust
const DEFAULT: &str = include_str!("../examples/config.toml");
```

```rust
pub fn load() -> Result<Config> {
    let path = paths::config_file()?;

    if !path.exists() {
        let parent = path.parent().context("Config path has no parent")?;
        paths::ensure_dir(parent)?;
        std::fs::write(&path, DEFAULT)
            .with_context(|| format!("failed to write {}", path.display()))?;
    }

    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let mut cfg: Config = toml::from_str::<Config>(&raw)
        .with_context(|| format!("failed to parse {}", path.display()))?;

    cfg.wallpaper_dir = paths::expand_tilde(&cfg.wallpaper_dir);

    Ok(cfg)
}
```

Sources: [src/config.rs:1-21](), [src/config.rs:25-42]()

There is also a helper to check valid image extensions:

```rust
pub fn is_valid_img(&self, img_ext: &str) -> bool {
    self.extensions.contains(&img_ext.to_string())
}
```

Sources: [src/config.rs:44-46]()

#### Configuration Fields Table

| Field           | Type              | Description                                       | Default Source            |
|----------------|-------------------|---------------------------------------------------|---------------------------|
| `wallpaper_dir`| `PathBuf`         | Directory containing wallpapers                   | `examples/config.toml`    |
| `backend`      | `String`          | Wallpaper backend identifier                      | `examples/config.toml`    |
| `sort`         | `String`          | Sorting mode (e.g. by name)                       | `examples/config.toml`    |
| `extensions`   | `Vec<String>`     | Allowed wallpaper file extensions                 | `examples/config.toml`    |
| `theme`        | `Theme`           | Theme integration config                          | `Theme::default()` or TOML|
| `bar`          | `Bar`             | Bar restart behavior and command                  | `Bar::default()` or TOML  |
| `session`      | `Session`         | Session startup commands                          | `Session::default()` or TOML |
| `notifications`| `Notifications`   | Notification toggles                              | `Notifications::default()` or TOML |

Sources: [src/config.rs:15-23](), [src/theme.rs:8-20](), [src/bar.rs:6-18](), [src/session.rs:6-16](), [src/notifications.rs:5-17]()

### Paths and XDG Integration

The `paths` module abstracts config and cache directories using `directories::ProjectDirs`:

```rust
pub fn project_dirs() -> Result<ProjectDirs> {
    ProjectDirs::from("", "", "rice").context("could not determine XDG dirs for rice")
}
```

```rust
pub fn config_dir() -> Result<PathBuf> {
    Ok(project_dirs()?.config_dir().to_path_buf())
}

pub fn cache_dir() -> Result<PathBuf> {
    Ok(project_dirs()?.cache_dir().to_path_buf())
}
```

```rust
pub fn config_file() -> Result<PathBuf> {
    Ok(config_dir()?.join("config.toml"))
}

pub fn state_file() -> Result<PathBuf> {
    Ok(cache_dir()?.join("state.json"))
}
```

Sources: [src/paths.rs:15-36]()

Directory creation is centralized via `ensure_dir`:

```rust
pub fn ensure_dir(path: &Path) -> Result<()> {
    std::fs::create_dir_all(path)
        .with_context(|| format!("failed to create {}", path.display()))
}
```

Sources: [src/paths.rs:38-43]()

Tilde expansion is handled for both bare `~` and `~/...` paths:

```rust
pub fn expand_tilde(path: &Path) -> PathBuf {
    let raw = path.to_string_lossy();

    if raw == "~" {
        return home_dir().unwrap_or_else(|| PathBuf::from(raw.as_ref()));
    }

    if let Some(rest) = raw.strip_prefix("~/") {
        let mut home = home_dir().unwrap_or_else(|| PathBuf::from("~"));
        home.push(rest);
        return home;
    }

    path.to_path_buf()
}
```

Sources: [src/paths.rs:45-61]()

#### Config and Paths Flow

```mermaid
graph TD
  LoadCfg["Config::load()"]
  CfgFile["config_file()"]
  EnsureDir["ensure_dir()"]
  DefaultTOML["Embedded DEFAULT"]
  ReadCfg["read_to_string()"]
  ParseTOML["toml::from_str()"]
  ExpandTilde["expand_tilde()"]

  LoadCfg --> CfgFile
  CfgFile --> EnsureDir
  EnsureDir --> DefaultTOML
  LoadCfg --> ReadCfg
  ReadCfg --> ParseTOML
  ParseTOML --> ExpandTilde
```

Sources: [src/config.rs:25-42](), [src/paths.rs:23-36](), [src/paths.rs:38-61]()

---

## State Management

Sources: [src/state.rs](), [src/paths.rs]()

### State Model (`State`)

`State` tracks the last-used wallpaper and backend in a JSON file under the cache directory:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

```rust
impl Default for State {
    fn default() -> Self {
        Self {
            wallpaper: None,
            backend: None,
        }
    }
}
```

Sources: [src/state.rs:5-20]()

### Loading State

If the state file does not exist, a default `State` is returned:

```rust
pub fn load() -> Result<State> {
    let path = paths::state_file()?;

    if (!path.exists()) {
        return Ok(State::default());  
    }
    
    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let state = serde_json::from_str(&raw)
        .with_context(|| format!("failed for parse {}", path.display()))?;

    Ok(state)
}
```

Sources: [src/state.rs:23-40]()

### Saving State

State is saved as pretty-printed JSON, ensuring the parent directory exists:

```rust
pub fn save(&self) -> Result<()> {
    let path = paths::state_file()?;
    let parent = path.parent().context("Path does not have a parent")?;
    
    paths::ensure_dir(parent)?;

    let json = serde_json::to_string_pretty(self).context("failed to serialize state")?;
    
    std::fs::write(&path, json)
        .with_context(|| format!("failed to write {}", path.display()))?;

    Ok(())
}
```

Sources: [src/state.rs:43-59]()

#### State Fields Table

| Field      | Type              | Description                             |
|-----------|-------------------|-----------------------------------------|
| `wallpaper` | `Option<PathBuf>` | Last applied wallpaper path, if any     |
| `backend`   | `Option<String>`  | Last used wallpaper backend, if any     |

Sources: [src/state.rs:5-13]()

#### State Lifecycle Diagram

```mermaid
graph TD
  WallCmd["wall::next/prev/start"]
  LoadState["State::load()"]
  UseState["Compute index / backend"]
  UpdateState["Update State fields"]
  SaveState["State::save()"]
  StateFile["state.json"]

  WallCmd --> LoadState
  LoadState --> UseState
  UseState --> UpdateState
  UpdateState --> SaveState
  SaveState --> StateFile
```

Sources: [src/wall/mod.rs](), [src/state.rs:23-59]()

---

## Wallpaper Management Architecture

Sources: [src/wall/mod.rs](), [src/wall/backend.rs](), [src/config.rs](), [src/theme.rs](), [src/state.rs]()

### Wallpaper Listing and Sorting

Wallpapers are listed from the configured directory and filtered by extension:

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
     Ok(images)
}
```

Sources: [src/wall/mod.rs:31-52](), [src/config.rs:44-46]()

The list is sorted lexicographically by filename when `sort == "name"` in config. Other sort options referenced in the README are not implemented in this function.  
Sources: [src/wall/mod.rs:45-50](), [README.md]()

### Stepping Through Wallpapers

The core navigation logic is implemented in `step(delta: isize)` and reused by `next()` and `prev()`:

```rust
fn step(delta: isize) -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;
    let n = images.len() as isize;

    let idx = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().position(|p| p == cur))
        .unwrap_or(0) as isize;

    let next = (idx + delta).rem_euclid(n) as usize;
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str());

    backend::set(&images[next], backend)?;
    theme::apply(&images[next], &cfg)?;
    state.wallpaper = Some(images[next].clone());
    state.backend = Some(backend.to_string());
    state.save()?;
    notification_success("Success", "Wallpaper and colors saved and set");
    println!("{}", images[next].display());
    Ok(())
}
```

```rust
pub fn next() -> Result<()> {
    step(1) 
}

pub fn prev() -> Result<()> {
    step(-1) 
}
```

Sources: [src/wall/mod.rs:54-83]()

Key behaviors:

- Loads config and state.
- Lists images and calculates current index from `state.wallpaper`.
- Computes next index using `rem_euclid` to wrap cyclically.
- Chooses backend from `state.backend` or config default.
- Calls backend to set wallpaper and theme to apply colors.
- Updates and saves state, sends success notification, and prints path.  
Sources: [src/wall/mod.rs:54-83](), [src/wall/backend.rs:5-17](), [src/theme.rs:22-38](), [src/state.rs:43-59](), [src/notifications.rs:20-32]()

### Starting Wallpaper Session

`start()` applies either the current state wallpaper (if it still exists) or the first image:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:85-112]()

### Wallpaper Backend Integration

The `backend` module wraps calls to external wallpaper tools:

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:5-17]()

`toggle` is declared but not implemented:

```rust
pub fn toggle(state: &State, cfg: &Config) -> Result<()> {
    Ok(())
}
```

Sources: [src/wall/backend.rs:19-21]()

#### Wallpaper Flow Diagram

```mermaid
graph TD
  WallCmd["wall::next/prev/start"]
  LoadCfg2["Config::load()"]
  LoadState2["State::load()"]
  ListImgs["list_images()"]
  ComputeIdx["Compute index"]
  ChooseBackend["Backend from state/cfg"]
  CallBackend["backend::set()"]
  ApplyTheme["theme::apply()"]
  UpdateState2["Update wallpaper/backend"]
  SaveState2["State::save()"]
  Notify["notification_success()"]

  WallCmd --> LoadCfg2
  WallCmd --> LoadState2
  LoadCfg2 --> ListImgs
  ListImgs --> ComputeIdx
  ComputeIdx --> ChooseBackend
  ChooseBackend --> CallBackend
  CallBackend --> ApplyTheme
  ApplyTheme --> UpdateState2
  UpdateState2 --> SaveState2
  SaveState2 --> Notify
```

Sources: [src/wall/mod.rs:54-83](), [src/wall/mod.rs:85-112](), [src/wall/backend.rs:5-17](), [src/theme.rs:22-38](), [src/state.rs:43-59](), [src/notifications.rs:20-32]()

---

## Theme and Bar Integration

Sources: [src/theme.rs](), [src/bar.rs](), [src/config.rs]()

### Theme Configuration and Application

`Theme` controls whether and how theming is applied:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Theme {
    enable: bool,
    command: String,
    args: Option<Vec<String>>
}

impl Default for Theme {
    fn default() -> Self {
        Self {
            enable: true,
            command: "wallust".into(),
            args: None,
        }
    }
}
```

Sources: [src/theme.rs:5-20]()

The `apply` function runs the configured theme command if enabled, passing `"run"` and the wallpaper path, plus any extra args:

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Sources: [src/theme.rs:22-38]()

### Bar Configuration and Restart

`Bar` defines bar behavior:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}

impl Default for Bar {
    fn default() -> Self {
        Self {
            restart_on_theme: true,
            command: "waybar".into(),
        }
    } 
}
```

Sources: [src/bar.rs:5-18]()

The `restart` function kills and restarts the bar process:

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:20-26]()

#### Theme and Bar Flow Diagram

```mermaid
graph TD
  WallApply["theme::apply() called"]
  CheckEnable["Check theme.enable"]
  Expand["expand_tilde(path)"]
  ToStr["path.to_str()"]
  BuildArgs["Build args: run + img + extra"]
  RunCmd["cmd::run(theme.command)"]
  CheckBar["cfg.bar.restart_on_theme"]
  BarRestart["bar::restart(cfg)"]

  WallApply --> CheckEnable
  CheckEnable --> Expand
  Expand --> ToStr
  ToStr --> BuildArgs
  BuildArgs --> RunCmd
  RunCmd --> CheckBar
  CheckBar --> BarRestart
```

Sources: [src/theme.rs:22-38](), [src/paths.rs:45-61](), [src/bar.rs:20-26](), [src/config.rs:15-23]()

---

## Session Startup

Sources: [src/session.rs](), [src/config.rs](), [src/wall/mod.rs]()

### Session Configuration

`Session` contains a list of commands to execute when starting a session:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}

impl Default for Session {
    fn default() -> Self {
        Self {
            exec: vec!["waybar".into(), "swaync".into(), "discord".into()],
        }
    }
}
```

Sources: [src/session.rs:4-16]()

### Session Start Flow

`session::start` loads config, runs each configured command via `std::process::Command::new`, and then triggers wallpaper start:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:18-29]()

#### Session Flow Diagram

```mermaid
graph TD
  SessCmd["session::start()"]
  LoadCfgS["Config::load()"]
  LoopExec["for exec in cfg.session.exec"]
  SpawnProc["Command::new(exec).spawn()"]
  WallStart["wall::start()"]

  SessCmd --> LoadCfgS
  LoadCfgS --> LoopExec
  LoopExec --> SpawnProc
  LoopExec --> WallStart
```

Sources: [src/session.rs:18-29](), [src/wall/mod.rs:85-112]()

---

## Notifications

Sources: [src/notifications.rs](), [src/wall/mod.rs]()

### Notification Configuration

`Notifications` stores toggles for enabling/disabling notifications, but these booleans are not currently used in the code paths that send notifications:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}

impl Default for Notifications {
    fn default() -> Self {
        Self {
            on_success: false,
            on_error: true,
        }
    }
}
```

Sources: [src/notifications.rs:5-17](), [src/config.rs:19-23]()

### Success and Error Notifications

Notifications are sent using `notify_rust`:

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}
```

```rust
pub fn notification_error(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("dialog-error")
        .hint(Hint::Category("transfer.error".to_string()))
        .urgency(Urgency::Critical)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:20-38]()

Wallpaper functions call `notification_success` directly:

```rust
notification_success("Success", "Wallpaper and colors saved and set");
```

```rust
notification_success("Success", "Rice successfully started");
```

Sources: [src/wall/mod.rs:78-79](), [src/wall/mod.rs:107-108]()

---

## External Command Execution

Sources: [src/cmd.rs](), [src/wall/backend.rs](), [src/theme.rs](), [src/bar.rs]()

The `cmd` module centralizes external command execution with error handling:

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:3-15]()

It is used by:

- `wall::backend::set` to call `hyprctl` or `swww`.  
  Sources: [src/wall/backend.rs:5-17](), [src/cmd.rs:3-15]()
- `theme::apply` to call the theme command (default `wallust`).  
  Sources: [src/theme.rs:22-38](), [src/cmd.rs:3-15]()
- `bar::restart` to call `pkill` on the bar command.  
  Sources: [src/bar.rs:20-23](), [src/cmd.rs:3-15]()

`bar::restart` additionally uses `std::process::Command::new` to start the bar process asynchronously.  
Sources: [src/bar.rs:20-26]()

---

## Error Handling

Sources: [src/error.rs](), [src/main.rs](), [src/cmd.rs](), [src/config.rs]()

The project uses `anyhow::Result` for error propagation. An alias is defined but not broadly used in the modules that import `anyhow::Result` directly:

```rust
pub type Result<T> = anyhow::Result<T>;
```

Sources: [src/error.rs:1]()

Many modules import `anyhow::{Context, Result}` or `anyhow::{bail, Context, Result}` directly and propagate errors with context, relying on the `?` operator.  
Sources: [src/config.rs:1-7](), [src/paths.rs:11-13](), [src/cmd.rs:3-7](), [src/state.rs:3-7](), [src/wall/backend.rs:2-4](), [src/theme.rs:3-6](), [src/bar.rs:2-4](), [src/session.rs:2-4]()

---

## Summary

The `rice` architecture is built around a clear modular design:

- CLI parsing and dispatch in `main` and `cli` route user intent into dedicated subsystems.
- Configuration and paths modules abstract filesystem layout and user settings, with safe defaults and tilde expansion.
- State persistence lets wallpaper and backend choices survive restarts.
- Wallpaper, backend, theme, and bar modules work together to change the desktop appearance while keeping logic in Rust rather than shell scripts.
- Session startup combines configured processes with wallpaper initialization for Hyprland sessions.
- Notifications and command execution are encapsulated, allowing consistent user feedback and error propagation.

This modular architecture keeps responsibilities separated and makes it straightforward to extend or modify behavior in individual areas (e.g., adding more backends, changing theme integration, or adjusting session startup) while preserving a consistent flow from CLI to external tools.  
Sources: [src/main.rs](), [src/cli.rs](), [src/config.rs](), [src/wall/mod.rs](), [src/wall/backend.rs](), [src/theme.rs](), [src/bar.rs](), [src/session.rs](), [src/state.rs](), [src/paths.rs](), [src/notifications.rs](), [src/cmd.rs](), [src/error.rs]()

---

<a id="page-module-map"></a>

## Module Map and Component Relationships

**Related Files**:
- `src/main.rs`
- `src/wall/mod.rs`
- `src/wall/backend.rs`
- `src/theme.rs`
- `src/bar.rs`
- `src/session.rs`
- `src/paths.rs`
- `src/notifications.rs`
- `src/cmd.rs`
- `src/error.rs`

**Related Pages**:
- [Architecture Overview](#page-arch-overview)
- [Extensibility and Customization](#page-extending-rice)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/cli.rs](https://github.com/Cody-will/rice/blob/master/src/cli.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/error.rs](https://github.com/Cody-will/rice/blob/master/src/error.rs)
- [README.md](https://github.com/Cody-will/rice/blob/master/README.md)
</details>

# Module Map and Component Relationships

## Introduction

The `rice` project is a small Rust CLI that orchestrates wallpaper management, theme generation, bar control, notifications, and session startup for a Hyprland-based desktop. Hyprland keybindings invoke the `rice` binary, which then coordinates actions across several focused modules instead of relying on shell scripts. `rice` manages wallpaper selection, applies themes via an external tool, restarts the status bar, dispatches notifications, and persists state across sessions.  
Sources: [README.md:1-40]()

This page documents the module map and component relationships in the `rice` codebase: how CLI commands map to modules, how configuration and state flow through the system, and how the wallpaper, theme, bar, session, and notification subsystems interact. It is intended as a structural guide for developers extending or maintaining the project.  
Sources: [src/main.rs:1-24](), [src/cli.rs:1-38](), [src/config.rs:1-38](), [src/state.rs:1-45]()

---

## High-Level Architecture

At a high level, `rice` is composed of:

- A CLI front-end (`cli`, `main`) that dispatches subcommands.
- Configuration and path management (`config`, `paths`).
- Persistent state tracking (`state`).
- Subsystems:
  - Wallpaper control (`wall`, `wall::backend`).
  - Theme application (`theme`).
  - Bar management (`bar`).
  - Session startup (`session`).
  - Notifications (`notifications`).
- A small command execution helper (`cmd`) and error alias (`error`).  
Sources: [src/main.rs:1-24](), [src/cli.rs:1-38](), [src/config.rs:1-38](), [src/paths.rs:1-68](), [src/state.rs:1-45](), [src/wall/mod.rs:1-98](), [src/wall/backend.rs:1-25](), [src/theme.rs:1-46](), [src/bar.rs:1-26](), [src/session.rs:1-29](), [src/notifications.rs:1-40](), [src/cmd.rs:1-18]()

### Top-Level Module Graph

The diagram below shows how the main modules depend on and call each other.

```mermaid
graph TD
  Main["main.rs"]
  Cli["cli.rs"]
  Config["config.rs"]
  Paths["paths.rs"]
  State["state.rs"]
  Wall["wall/mod.rs"]
  Backend["wall/backend.rs"]
  Theme["theme.rs"]
  Bar["bar.rs"]
  Session["session.rs"]
  Notify["notifications.rs"]
  Cmd["cmd.rs"]
  Error["error.rs"]

  Main --> Cli
  Main --> Wall
  Main --> Bar
  Main --> Session
  Main --> Config

  Config --> Paths
  Config --> Theme
  Config --> Bar
  Config --> Session
  Config --> Notify

  State --> Paths

  Wall --> Config
  Wall --> State
  Wall --> Backend
  Wall --> Theme
  Wall --> Notify

  Backend --> Cmd

  Theme --> Config
  Theme --> Paths
  Theme --> Cmd
  Theme --> Bar

  Bar --> Cmd
  Bar --> Config

  Session --> Config
  Session --> Wall

  Notify -->|independent| Notify

  Cmd --> Error
```

This illustrates the central role of `Config` and `State` as shared data providers for the subsystems, and `Cmd` as the unified external command executor.  
Sources: [src/main.rs:1-24](), [src/cli.rs:1-38](), [src/config.rs:1-38](), [src/paths.rs:1-68](), [src/state.rs:1-45](), [src/wall/mod.rs:1-98](), [src/wall/backend.rs:1-25](), [src/theme.rs:1-46](), [src/bar.rs:1-26](), [src/session.rs:1-29](), [src/cmd.rs:1-18]()

---

## CLI Entry and Command Dispatch

Sources: [src/main.rs](), [src/cli.rs]()

### CLI Structure

`cli.rs` defines the command-line interface using `clap::Parser` and `Subcommand`. The CLI supports three top-level subcommands: `wall`, `bar`, and `session`, each with its own actions.  
Sources: [src/cli.rs:1-38]()

```rust
#[derive(Parser)]
#[command(name = "rice", about = "Hyprland helpers")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Command,
}

#[derive(Subcommand)]
pub enum Command {
    Wall { #[command(subcommand)] action: WallAction },
    Bar  { #[command(subcommand)] action: BarAction },
    Session { #[command(subcommand)] action: SessionAction },
}
```

Sources: [src/cli.rs:1-23]()

Supported sub-actions are:

| Command | Action  | Effect (high level)                      |
|--------:|---------|-------------------------------------------|
| `wall`  | `Next`  | Move to next wallpaper                    |
| `wall`  | `Prev`  | Move to previous wallpaper                |
| `wall`  | `Start` | Start with last or first wallpaper        |
| `bar`   | `Restart` | Restart bar using configured command   |
| `session` | `Start` | Start configured session and wallpaper |
Sources: [src/cli.rs:25-38](), [src/main.rs:7-24]()

### Main Dispatch Logic

`main.rs` wires parsed CLI commands to module functions and handles the top-level `Result`.  
Sources: [src/main.rs:1-24]()

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

Sources: [src/main.rs:9-24]()

### CLI to Module Flow (Sequence Diagram)

The following diagram shows a `rice wall next` call from CLI to wallpaper subsystem.

```mermaid
sequenceDiagram
  autonumber
  participant User as actor User
  participant Shell as boundary Shell
  participant Rice as control main.rs
  participant Clap as control cli.rs
  participant Wall as control wall/mod.rs
  participant Config as entity config.rs
  participant State as entity state.rs
  participant Backend as control wall/backend.rs
  participant Theme as control theme.rs
  participant Bar as control bar.rs
  participant Cmd as control cmd.rs
  participant Notify as control notifications.rs

  User->>Shell: run "rice wall next"
  Shell->>+Rice: exec rice
  Rice->>+Clap: parse args
  Clap-->>-Rice: Command::Wall{Next}
  Rice->>+Wall: next()
  Wall->>+Config: Config::load()
  Config-->>-Wall: Config
  Wall->>+State: State::load()
  State-->>-Wall: State
  Wall->>+Backend: backend::set(path, backend)
  Backend->>+Cmd: run(bin, args)
  Cmd-->>-Backend: status ok or error
  Backend-->>-Wall: Result
  Wall->>+Theme: apply(path, &Config)
  Theme->>+Cmd: run("wallust", args)
  Cmd-->>-Theme: Result
  Theme->>+Bar: restart(&Config) (conditional)
  Bar->>+Cmd: run("pkill", &[bar_cmd])
  Cmd-->>-Bar: Result
  Bar-->>-Theme: Result
  Theme-->>-Wall: Result
  Wall->>+State: save()
  State-->>-Wall: Result
  Wall->>+Notify: notification_success(...)
  Notify-->>-Wall: ()
  Wall-->>-Rice: Result
  Rice-->>-Shell: exit code
```

Sources: [src/main.rs:9-24](), [src/wall/mod.rs:36-71](), [src/wall/backend.rs:1-19](), [src/theme.rs:24-46](), [src/bar.rs:17-26](), [src/config.rs:19-38](), [src/state.rs:24-45](), [src/cmd.rs:1-18](), [src/notifications.rs:20-32]()

---

## Configuration and Path Management

Sources: [src/config.rs](), [src/paths.rs]()

### Config Structure and Defaults

`Config` represents user configuration loaded from `~/.config/rice/config.toml`. If the file does not exist, it is created from an embedded TOML default.  
Sources: [src/config.rs:1-38](), [src/paths.rs:17-29]()

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:9-19]()

Key behaviors:

- `Config::load`:
  - Resolves config file path via `paths::config_file`.
  - If missing, creates the directory (`paths::ensure_dir`) and writes `DEFAULT` embedded TOML.
  - Reads and parses TOML into `Config`.
  - Expands `wallpaper_dir` `~` via `paths::expand_tilde`.  
Sources: [src/config.rs:19-38](), [src/paths.rs:23-34](), [src/paths.rs:47-68]()

- `is_valid_img(&self, img_ext: &str) -> bool` returns true if extension is in `extensions`.  
Sources: [src/config.rs:40-43]()

#### Config Fields Summary

| Field          | Type             | Description                                           |
|----------------|------------------|-------------------------------------------------------|
| `wallpaper_dir` | `PathBuf`       | Directory containing wallpapers                       |
| `backend`      | `String`         | Wallpaper backend identifier (e.g. `swww`)            |
| `sort`         | `String`         | Sorting strategy for wallpapers (e.g. `name`)        |
| `extensions`   | `Vec<String>`    | Allowed file extensions for wallpapers               |
| `theme`        | `Theme`          | Theme subsystem configuration                         |
| `bar`          | `Bar`            | Bar subsystem configuration                           |
| `session`      | `Session`        | Session startup commands                              |
| `notifications` | `Notifications` | Notification toggles                                  |
Sources: [src/config.rs:9-19](), [src/theme.rs:7-20](), [src/bar.rs:7-18](), [src/session.rs:7-18](), [src/notifications.rs:7-18]()

### Paths and XDG Integration

`paths.rs` isolates filesystem location logic and directory creation.  
Sources: [src/paths.rs:1-68]()

Key functions:

| Function         | Return           | Description                                          |
|------------------|------------------|------------------------------------------------------|
| `project_dirs`   | `Result<ProjectDirs>` | Resolves XDG-based project directories (`rice`) |
| `config_dir`     | `Result<PathBuf>` | `~/.config/rice`                                     |
| `cache_dir`      | `Result<PathBuf>` | `~/.cache/rice`                                      |
| `config_file`    | `Result<PathBuf>` | `~/.config/rice/config.toml`                         |
| `state_file`     | `Result<PathBuf>` | `~/.cache/rice/state.json`                           |
| `ensure_dir`     | `Result<()>`      | Recursive `mkdir -p` for a directory path            |
| `expand_tilde`   | `PathBuf`         | Expands leading `~` (`~`, `~/...`) to `$HOME`        |
Sources: [src/paths.rs:17-68]()

```mermaid
graph TD
  ConfigLoad["Config::load"]
  ConfigFile["paths::config_file"]
  EnsureDir["paths::ensure_dir"]
  ExpandTilde["paths::expand_tilde"]
  StateFile["paths::state_file"]

  ConfigLoad --> ConfigFile
  ConfigLoad --> EnsureDir
  ConfigLoad --> ExpandTilde
  StateFile --> EnsureDir
```

This diagram shows how configuration and state consumers depend on `paths` for consistent filesystem locations.  
Sources: [src/config.rs:19-38](), [src/state.rs:24-45](), [src/paths.rs:23-34](), [src/paths.rs:36-45](), [src/paths.rs:56-68]()

---

## Persistent State Management

Sources: [src/state.rs]()

`State` keeps the current wallpaper path and selected backend in `~/.cache/rice/state.json`.  
Sources: [src/state.rs:1-17](), [src/paths.rs:36-45]()

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:7-13]()

- `Default` sets both fields to `None`.  
  Sources: [src/state.rs:15-22]()

- `State::load`:
  - If state file does not exist, returns `State::default()`.
  - Otherwise, reads JSON and deserializes it.  
  Sources: [src/state.rs:24-39]()

- `State::save`:
  - Ensures parent directory exists via `paths::ensure_dir`.
  - Serializes to pretty JSON and writes.  
  Sources: [src/state.rs:41-45]()

### State Consumers

State is consumed primarily by the wallpaper module:

- `wall::step` loads and updates `state.wallpaper` and `state.backend`.  
  Sources: [src/wall/mod.rs:36-71]()

- `wall::start` also reads prior state and updates it.  
  Sources: [src/wall/mod.rs:73-98]()

```mermaid
graph TD
  WallNext["wall::next/prev"]
  WallStart["wall::start"]
  StateLoad["State::load"]
  StateSave["State::save"]
  StateFile["paths::state_file"]

  WallNext --> StateLoad
  WallStart --> StateLoad
  StateLoad --> StateFile
  WallNext --> StateSave
  WallStart --> StateSave
  StateSave --> StateFile
```

Sources: [src/wall/mod.rs:36-71](), [src/wall/mod.rs:73-98](), [src/state.rs:24-45](), [src/paths.rs:36-45]()

---

## Wallpaper Subsystem

Sources: [src/wall/mod.rs](), [src/wall/backend.rs](), [src/config.rs](), [src/theme.rs](), [src/state.rs]()

### Wallpaper Listing and Selection

`wall/mod.rs` encapsulates wallpaper management: listing images, navigating next/prev, and starting the session wallpaper.  
Sources: [src/wall/mod.rs:1-98]()

Key elements:

- `list_images(cfg: &Config) -> Result<Vec<PathBuf>>`
  - Reads `cfg.wallpaper_dir`.
  - Filters directory entries to files whose extension passes `cfg.is_valid_img`.
  - Errors if no wallpapers are found.
  - Sorts by name if `cfg.sort == "name"`.  
  Sources: [src/wall/mod.rs:9-30](), [src/config.rs:40-43]()

- `step(delta: isize) -> Result<()>`
  - Loads `Config` and `State`.
  - Obtains images via `list_images`.
  - Computes current index based on `state.wallpaper` position in images list (default 0).
  - Computes next index with `rem_euclid` to wrap around.
  - Determines backend from `state.backend` or `cfg.backend`.
  - Calls `backend::set`, `theme::apply`, updates `State`, saves it, sends success notification, prints new wallpaper path.  
  Sources: [src/wall/mod.rs:32-71]()

- Public API:
  - `next()` calls `step(1)`.
  - `prev()` calls `step(-1)`.
  - `start()` restores last wallpaper or first image; applies backend and theme; updates state; sends notification.  
  Sources: [src/wall/mod.rs:73-98]()

### Backend Interaction

`wall/backend.rs` maps logical backend strings to actual external commands.  
Sources: [src/wall/backend.rs:1-25]()

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:5-19]()

`toggle` is currently a stub that returns `Ok(())` and does not change state.  
Sources: [src/wall/backend.rs:21-25]()

### Wallpaper Flow Diagram

```mermaid
graph TD
  WallCmd["wall::next/prev/start"]
  LoadCfg["Config::load"]
  LoadState["State::load"]
  ListImages["list_images"]
  BackendSet["backend::set"]
  ApplyTheme["theme::apply"]
  SaveState["State::save"]
  NotifyOk["notification_success"]

  WallCmd --> LoadCfg
  WallCmd --> LoadState
  WallCmd --> ListImages
  WallCmd --> BackendSet
  BackendSet --> ApplyTheme
  ApplyTheme --> SaveState
  SaveState --> NotifyOk
```

This shows wallpaper actions as orchestrators of config, state, backend setting, theme application, and notifications.  
Sources: [src/wall/mod.rs:32-71](), [src/wall/mod.rs:73-98](), [src/wall/backend.rs:5-19](), [src/theme.rs:24-46](), [src/state.rs:24-45](), [src/notifications.rs:20-32]()

---

## Theme Application and Bar Restart

Sources: [src/theme.rs](), [src/bar.rs](), [src/config.rs]()

### Theme Configuration and Defaults

`Theme` represents how theming is applied, typically via the `wallust` command.  
Sources: [src/theme.rs:1-20]()

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Theme {
    enable: bool,
    command: String,
    args: Option<Vec<String>>
}
```

Sources: [src/theme.rs:7-13]()

Default values:

- `enable = true`
- `command = "wallust"`
- `args = None`  
Sources: [src/theme.rs:15-20]()

### Theme Application Logic

`apply(path: &Path, cfg: &Config) -> Result<()>` is called from the wallpaper module after setting the new wallpaper.  
Sources: [src/theme.rs:22-46](), [src/wall/mod.rs:36-71]()

Behavior:

1. If `cfg.theme.enable` is false, return immediately.
2. Expand `path` using `paths::expand_tilde`.
3. Convert path to UTF-8 string.
4. Build arguments: `["run", <img_path>, ...extra_args]`.
5. Call `cmd::run` with `cfg.theme.command` and built arguments.
6. If `cfg.bar.restart_on_theme` is true, invoke `bar::restart(cfg)`.  
Sources: [src/theme.rs:22-46](), [src/config.rs:9-19](), [src/bar.rs:17-26]()

### Bar Configuration and Restart

`Bar` contains bar-related configuration.  
Sources: [src/bar.rs:1-18]()

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}
```

Sources: [src/bar.rs:7-13]()

Default:

- `restart_on_theme = true`
- `command = "waybar"`  
Sources: [src/bar.rs:15-20]()

`restart(cfg: &Config) -> Result<()>`:

1. Runs `pkill` with `cfg.bar.command` as argument via `cmd::run`.
2. Spawns a new process for `cfg.bar.command`.  
Sources: [src/bar.rs:17-26]()

### Theme–Bar Relationship Diagram

```mermaid
graph TD
  WallStep["wall::step/start"]
  ThemeApply["theme::apply"]
  ExpandTilde["paths::expand_tilde"]
  ThemeCmd["cmd::run(theme)"]
  BarRestart["bar::restart"]
  PkillBar["cmd::run(pkill)"]
  SpawnBar["Command::new(bar)"]

  WallStep --> ThemeApply
  ThemeApply --> ExpandTilde
  ThemeApply --> ThemeCmd
  ThemeApply --> BarRestart
  BarRestart --> PkillBar
  BarRestart --> SpawnBar
```

This shows how a wallpaper change cascades into theme application and optional bar restart.  
Sources: [src/wall/mod.rs:36-71](), [src/theme.rs:22-46](), [src/bar.rs:17-26](), [src/paths.rs:56-68](), [src/cmd.rs:1-18]()

---

## Session Startup

Sources: [src/session.rs](), [src/config.rs](), [src/wall/mod.rs]()

`Session` describes processes to start when a Hyprland session begins, plus automatic wallpaper initialization.  
Sources: [src/session.rs:1-29]()

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}
```

Sources: [src/session.rs:7-11]()

Default `exec` list contains:

- `"waybar"`
- `"swaync"`
- `"discord"`  
Sources: [src/session.rs:13-18]()

`session::start()`:

1. Loads `Config`.
2. Iterates `cfg.session.exec`.
3. For each entry, spawns a process with `Command::new(&exec).spawn()`.
4. Calls `crate::wall::start()` to apply wallpaper and theme based on state.  
Sources: [src/session.rs:20-29](), [src/wall/mod.rs:73-98]()

### Session Flow Diagram

```mermaid
graph TD
  SessionStart["session::start"]
  LoadCfg["Config::load"]
  LoopExec["for exec in cfg.session.exec"]
  SpawnCmd["Command::new(exec).spawn()"]
  WallStart["wall::start"]

  SessionStart --> LoadCfg
  SessionStart --> LoopExec
  LoopExec --> SpawnCmd
  SessionStart --> WallStart
```

This illustrates how a session start triggers background processes and restores the wallpaper/theme.  
Sources: [src/session.rs:20-29](), [src/config.rs:19-38](), [src/wall/mod.rs:73-98]()

---

## Notifications

Sources: [src/notifications.rs](), [src/wall/mod.rs](), [src/config.rs]()

### Notification Configuration

`Notifications` holds flags controlling notification behavior, though the current code does not yet consult these flags when dispatching.  
Sources: [src/notifications.rs:1-18](), [src/config.rs:9-19]()

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}
```

Sources: [src/notifications.rs:7-13]()

Defaults:

- `on_success = false`
- `on_error = true`  
Sources: [src/notifications.rs:15-22]()

### Notification Helpers

Two helper functions wrap `notify_rust::Notification`:

- `notification_success(summary, body)`
  - Uses app name `"Rice"`.
  - Icon `"emblem-success"`.
  - Category `"transfer.complete"`.
  - Urgency `Normal`.  
  Sources: [src/notifications.rs:20-32]()

- `notification_error(summary, body)`
  - Uses app name `"Rice"`.
  - Icon `"dialog-error"`.
  - Category `"transfer.error"`.
  - Urgency `Critical`.  
  Sources: [src/notifications.rs:34-40]()

Currently, `wall::step` and `wall::start` call `notification_success` directly, without checking `cfg.notifications`.  
Sources: [src/wall/mod.rs:57-71](), [src/wall/mod.rs:92-98]()

### Notification Usage Diagram

```mermaid
graph TD
  WallOps["wall::step/start"]
  NotifySuccess["notification_success"]
  NotifyError["notification_error"]
  ExternalNotify["notify_rust::Notification"]

  WallOps --> NotifySuccess
  NotifySuccess --> ExternalNotify
  NotifyError --> ExternalNotify
```

Sources: [src/wall/mod.rs:57-71](), [src/wall/mod.rs:92-98](), [src/notifications.rs:20-40]()

---

## Command Execution Helper

Sources: [src/cmd.rs](), [src/wall/backend.rs](), [src/theme.rs](), [src/bar.rs]()

`cmd::run(bin, args)` is a small helper for running external programs and ensuring success.  
Sources: [src/cmd.rs:1-18]()

Behavior:

1. Builds `Command::new(bin).args(args).status()`.
2. Adds context `"failed to start {bin}"` on I/O errors.
3. If exit status is not success, returns an error `"{bin} exited with {status}"`.  
Sources: [src/cmd.rs:3-15]()

Consumers include:

- `wall::backend::set` to drive wallpaper backends (`hyprctl hyprpaper`, `swww`).  
  Sources: [src/wall/backend.rs:5-19]()

- `theme::apply` to run `wallust` (or other configured theme command).  
  Sources: [src/theme.rs:35-42]()

- `bar::restart` to call `pkill` on the bar command.  
  Sources: [src/bar.rs:17-21]()

```mermaid
graph TD
  BackendSet["backend::set"]
  ThemeApply["theme::apply"]
  BarRestart["bar::restart"]
  CmdRun["cmd::run"]

  BackendSet --> CmdRun
  ThemeApply --> CmdRun
  BarRestart --> CmdRun
```

Sources: [src/wall/backend.rs:5-19](), [src/theme.rs:35-42](), [src/bar.rs:17-21](), [src/cmd.rs:3-15]()

---

## Summary of Key Data Structures

| Component     | Type / Module      | Primary Responsibility                         |
|---------------|--------------------|-----------------------------------------------|
| `Cli`         | `cli.rs`           | Parse top-level and subcommands               |
| `Command`     | `cli.rs`           | Route to `wall`, `bar`, `session` logic      |
| `Config`      | `config.rs`        | Global runtime configuration                  |
| `Theme`       | `theme.rs`         | Theme engine configuration                    |
| `Bar`         | `bar.rs`           | Bar restart settings                          |
| `Session`     | `session.rs`       | Session startup program list                  |
| `Notifications` | `notifications.rs` | Notification preferences                    |
| `State`       | `state.rs`         | Current wallpaper and backend                 |
| `paths`       | `paths.rs`         | Config/state file locations, tilde expansion  |
| `wall`        | `wall/mod.rs`      | Wallpaper navigation and start logic          |
| `backend`     | `wall/backend.rs`  | Backend-specific wallpaper commands           |
| `cmd::run`    | `cmd.rs`           | External command execution with error checks  |
Sources: [src/cli.rs:1-38](), [src/config.rs:9-19](), [src/theme.rs:7-20](), [src/bar.rs:7-18](), [src/session.rs:7-18](), [src/notifications.rs:7-18](), [src/state.rs:7-13](), [src/paths.rs:17-45](), [src/wall/mod.rs:9-30](), [src/wall/backend.rs:5-19](), [src/cmd.rs:3-15]()

---

## Conclusion

The `rice` project is organized around a clear separation of concerns: CLI parsing, configuration and path handling, persistent state, and focused subsystems for wallpaper, theme, bar, session, and notifications. Configuration and state form the backbone through which commands orchestrate desktop behavior, while the `cmd` helper centralizes external process execution. Understanding these module relationships is essential for safely extending capabilities such as new wallpaper backends, additional theme commands, or richer notification behavior without breaking existing flows.  
Sources: [src/main.rs:1-24](), [src/config.rs:9-38](), [src/state.rs:7-45](), [src/wall/mod.rs:9-98](), [src/theme.rs:7-46](), [src/bar.rs:7-26](), [src/session.rs:7-29](), [src/notifications.rs:7-40](), [src/cmd.rs:1-18]()

---

<a id="page-wall-management"></a>

## Wallpaper Management and Backends

**Related Files**:
- `src/wall/mod.rs`
- `src/wall/backend.rs`
- `src/config.rs`
- `examples/config.toml`
- `src/state.rs`

**Related Pages**:
- [Configuration and State Management](#page-config-and-state)
- [Theme Application and Bar Control](#page-theme-and-bar)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/cli.rs](https://github.com/Cody-will/rice/blob/master/src/cli.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/error.rs](https://github.com/Cody-will/rice/blob/master/src/error.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
</details>

# Wallpaper Management and Backends

## Introduction

The wallpaper management subsystem in `rice` is responsible for selecting wallpapers from a configured directory, cycling through them, remembering the current choice, and applying the wallpaper using one of several supported backends. It also integrates with the theming system to derive colors from the current wallpaper and optionally restart the status bar when themes change.  
Sources: [src/wall/mod.rs](), [src/wall/backend.rs](), [src/config.rs](), [src/state.rs](), [src/theme.rs]()

At a high level, the CLI exposes `rice wall next`, `rice wall prev`, and `rice wall start` commands that orchestrate configuration loading, state management, image discovery, backend invocation, theme application, and success notifications. The wallpaper system collaborates with configuration, theme, bar, notifications, and session modules to provide a cohesive desktop experience.  
Sources: [src/main.rs:1-23](), [src/cli.rs:1-39](), [src/session.rs:1-29]()

---

## High-Level Architecture

Sources: [src/wall/mod.rs:1-103](), [src/wall/backend.rs:1-24](), [src/config.rs:1-49](), [src/state.rs:1-63](), [src/theme.rs:1-55]()

The wallpaper management architecture is centered around the `wall` module, which coordinates:

- `Config` for configuration and wallpaper directory behavior.
- `State` for persistent tracking of the current wallpaper and backend.
- `backend` module for calling external wallpaper tools.
- `theme` module for invoking the theme engine based on the current wallpaper.
- `notifications` module for success feedback to the user.

### Component Overview

| Component        | Responsibility                                                                 |
|------------------|---------------------------------------------------------------------------------|
| `wall::list_images` | Discover and filter valid wallpaper files from the configured directory.      |
| `wall::step`        | Core logic for moving forward or backward through the wallpaper list.        |
| `wall::next/prev`   | User-facing helpers that call `step` with `+1` or `-1`.                      |
| `wall::start`       | Initialize wallpaper and theme using existing state or the first image.      |
| `wall::backend::set`| Apply a chosen image via a specific backend (`swww`, `hyprpaper`, `none`).   |
| `Config`            | Defines wallpaper directory, backend, sort mode, extensions, and theme/bar.  |
| `State`             | Persists current wallpaper path and backend in cache.                        |
| `Theme::apply`      | Runs the theme command (e.g., `wallust`) on the chosen wallpaper.            |

Sources: [src/wall/mod.rs:1-103](), [src/wall/backend.rs:1-24](), [src/config.rs:1-48](), [src/state.rs:1-63](), [src/theme.rs:1-55]()

### Top‑Down Flow Diagram

```mermaid
graph TD
  Cli["CLI command"] --> Main["main()"]
  Main["main()"] --> WallCmd["Wall actions"]
  WallCmd["Wall actions"] --> NextPrev["next / prev / start"]
  NextPrev["next / prev / start"] --> List["list_images()"]
  NextPrev["next / prev / start"] --> StateLoad["State::load()"]
  NextPrev["next / prev / start"] --> CfgLoad["Config::load()"]
  NextPrev["next / prev / start"] --> BackendSet["backend::set()"]
  NextPrev["next / prev / start"] --> ThemeApply["theme::apply()"]
  NextPrev["next / prev / start"] --> StateSave["State::save()"]
  NextPrev["next / prev / start"] --> NotifyOk["notification_success()"]
```

This diagram shows how a `wall` command flows from CLI parsing into configuration and state management, through backend invocation and theme application, and finally to user notification.  
Sources: [src/main.rs:1-23](), [src/cli.rs:1-39](), [src/wall/mod.rs:1-103](), [src/theme.rs:29-55](), [src/notifications.rs:1-39]()

---

## CLI Integration and Entry Points

Sources: [src/main.rs:1-23](), [src/cli.rs:1-39]()

### CLI Commands

The CLI defines a `wall` subcommand with three actions:

- `Next`
- `Prev`
- `Start`

These map directly to the functions `wall::next`, `wall::prev`, and `wall::start`.  
Sources: [src/cli.rs:13-27]()

```rust
#[derive(Subcommand)]
pub enum WallAction {
    Next,
    Prev,
    Start,
}
```

Sources: [src/cli.rs:23-27]()

### Dispatch from `main`

`main` parses CLI arguments and dispatches to the appropriate `wall` function based on the `WallAction`.  

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        // ...
    }
    Ok(())
}
```

Sources: [src/main.rs:11-23]()

```mermaid
graph TD
  Start["main()"] --> Parse["Cli::parse()"]
  Parse["Cli::parse()"] --> MatchCmd["match Command"]
  MatchCmd["match Command"] --> WallBranch["Command::Wall"]
  WallBranch["Command::Wall"] --> MatchAction["match WallAction"]
  MatchAction["match WallAction"] --> CallNext["wall::next()"]
  MatchAction["match WallAction"] --> CallPrev["wall::prev()"]
  MatchAction["match WallAction"] --> CallStart["wall::start()"]
```

This diagram shows how the `wall` actions are wired from CLI parsing into the `wall` module API.  
Sources: [src/main.rs:11-23](), [src/cli.rs:13-27]()

---

## Configuration Model for Wallpapers and Backends

Sources: [src/config.rs:1-49](), [src/theme.rs:1-28](), [src/bar.rs:1-27](), [src/session.rs:1-22](), [src/paths.rs:29-63]()

### `Config` Structure

The `Config` struct carries all configuration needed by wallpaper management:

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:15-24]()

Key fields relevant to wallpapers and backends:

| Field           | Type            | Description                                                                 |
|----------------|-----------------|-----------------------------------------------------------------------------|
| `wallpaper_dir`| `PathBuf`       | Directory containing wallpaper images; `~` is expanded at load time.       |
| `backend`      | `String`        | Default wallpaper backend name (`swww`, `hyprpaper`, `mpvpaper`, `none`).  |
| `sort`         | `String`        | Sorting mode for wallpapers (e.g., `"name"`).                              |
| `extensions`   | `Vec<String>`   | Allowed image file extensions.                                             |

Sources: [src/config.rs:15-24]()

`Config::load` ensures a config file exists, loads it, parses it, and expands `wallpaper_dir` using `paths::expand_tilde`:

```rust
pub fn load() -> Result<Config> {
    let path = paths::config_file()?;

    if !path.exists() {
        let parent = path.parent().context("Config path has no parent")?;
        paths::ensure_dir(parent)?;
        std::fs::write(&path, DEFAULT)
            .with_context(|| format!("failed to write {}", path.display()))?;
    }

    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let mut cfg: Config = toml::from_str::<Config>(&raw)
        .with_context(|| format!("failed to parse {}", path.display()))?;

    cfg.wallpaper_dir = paths::expand_tilde(&cfg.wallpaper_dir);

    Ok(cfg)
}
```

Sources: [src/config.rs:27-46](), [src/paths.rs:45-63]()

### Image Extension Validation

Wallpaper files are filtered by extension using `Config::is_valid_img`:

```rust
pub fn is_valid_img(&self, img_ext: &str) -> bool {
    self.extensions.contains(&img_ext.to_string())
}
```

Sources: [src/config.rs:48-50]()

This function is used by the wallpaper discovery logic to ensure only configured extensions are considered.  
Sources: [src/wall/mod.rs:11-20]()

---

## Persistent Wallpaper State

Sources: [src/state.rs:1-63](), [src/paths.rs:35-44](), [src/wall/mod.rs:26-47]()

### `State` Structure

Wallpaper state tracks the current wallpaper path and backend:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:8-14]()

Defaults are `None` for both fields:

```rust
impl Default for State {
    fn default() -> Self {
        Self {
            wallpaper: None,
            backend: None,
        }
    }
}
```

Sources: [src/state.rs:17-24]()

The state is stored at `~/.cache/rice/state.json` via `paths::state_file`:

```rust
pub fn state_file() -> Result<PathBuf> {
    Ok(cache_dir()?.join("state.json"))
}
```

Sources: [src/paths.rs:40-44]()

### Loading and Saving State

`State::load`:

- Returns default state if the file does not exist.
- Otherwise reads and deserializes JSON.

```rust
pub fn load() -> Result<State> {
    let path = paths::state_file()?;

    if !path.exists() {
        return Ok(State::default());  
    }
    
    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let state = serde_json::from_str(&raw)
        .with_context(|| format!("failed for parse {}", path.display()))?;

    Ok(state)
}
```

Sources: [src/state.rs:27-45]()

`State::save`:

- Ensures the parent directory exists.
- Serializes the state to pretty JSON and writes it.

```rust
pub fn save(&self) -> Result<()> {
    let path = paths::state_file()?;
    let parent = path.parent().context("Path does not have a parent")?;
    
    paths::ensure_dir(parent)?;

    let json = serde_json::to_string_pretty(self).context("failed to serialize state")?;
    
    std::fs::write(&path, json)
        .with_context(|| format!("failed to write {}", path.display()))?;

    Ok(())
}
```

Sources: [src/state.rs:48-62](), [src/paths.rs:52-57]()

`State` is updated by wallpaper operations to remember the last used wallpaper and backend.  
Sources: [src/wall/mod.rs:32-47](), [src/wall/mod.rs:73-88]()

---

## Wallpaper Discovery and Selection

Sources: [src/wall/mod.rs:1-47](), [src/config.rs:15-24](), [src/config.rs:48-50]()

### `list_images`: Discovering Wallpaper Files

`list_images` reads the configured wallpaper directory, filters files by extension, and optionally sorts them:

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
     Ok(images)
}
```

Sources: [src/wall/mod.rs:5-24]()

Key behaviors:

- Uses `cfg.wallpaper_dir` as the directory source.
- Ignores non-files and files whose extension (lowercased) is not in `cfg.extensions`.
- Fails with an error if no images are found.
- If `cfg.sort == "name"`, sorts the file paths lexicographically.

### Summary Table: Image Discovery

| Aspect            | Behavior                                                                              |
|------------------|----------------------------------------------------------------------------------------|
| Directory         | `cfg.wallpaper_dir`                                                                   |
| File filter       | `path.is_file()`                                                                      |
| Extension filter  | `path.extension()` exists and `cfg.is_valid_img` returns `true`.                      |
| Empty directory   | Returns an error: `"no wallpapers in {dir}"`.                                         |
| Sorting           | If `cfg.sort == "name"`, `images.sort()` is applied.                                  |

Sources: [src/wall/mod.rs:5-24](), [src/config.rs:48-50]()

```mermaid
graph TD
  Start["list_images()"] --> ReadDir["fs::read_dir()"]
  ReadDir["fs::read_dir()"] --> Entries["collect entries"]
  Entries["collect entries"] --> ToPath["entry.path()"]
  ToPath["entry.path()"] --> FilterFile["filter is_file()"]
  FilterFile["filter is_file()"] --> FilterExt["filter extension valid"]
  FilterExt["filter extension valid"] --> Collect["collect Vec<PathBuf>"]
  Collect["collect Vec<PathBuf>"] --> CheckEmpty["check empty"]
  CheckEmpty["check empty"] --> SortCheck["if sort == name"]
  SortCheck["if sort == name"] --> Sorted["sort images"]
  SortCheck["if sort == name"] --> Return["return images"]
```

This flow describes how `list_images` reads the directory, filters and sorts wallpapers before returning them.  
Sources: [src/wall/mod.rs:5-24]()

---

## Core Navigation Logic: Next and Previous Wallpaper

Sources: [src/wall/mod.rs:26-47](), [src/state.rs:8-24](), [src/wall/backend.rs:1-17](), [src/theme.rs:29-55](), [src/notifications.rs:16-33]()

### `step(delta)`: Central Navigation Function

`step` encapsulates the logic for moving through the wallpaper list forwards or backwards:

```rust
fn step(delta: isize) -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;
    let n = images.len() as isize;

    let idx = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().position(|p| p == cur))
        .unwrap_or(0) as isize;

    let next = (idx + delta).rem_euclid(n) as usize;
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str());

    backend::set(&images[next], backend)?;
    theme::apply(&images[next], &cfg)?;
    state.wallpaper = Some(images[next].clone());
    state.backend = Some(backend.to_string());
    state.save()?;
    notification_success("Success", "Wallpaper and colors saved and set");
    println!("{}", images[next].display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:26-47]()

Behavior:

1. Loads configuration and previous state.
2. Calls `list_images` to get the ordered list of wallpapers.
3. Determines the current index based on `state.wallpaper`:
   - Finds the position of the current wallpaper in `images` if present.
   - Falls back to index `0` if not present.
4. Computes the next index using `(idx + delta).rem_euclid(n)` for wrap-around.
5. Determines the effective backend:
   - Uses `state.backend` if present, otherwise defaults to `cfg.backend`.
6. Calls `backend::set` to set the wallpaper.
7. Calls `theme::apply` to apply theming based on the new wallpaper.
8. Updates `state.wallpaper` and `state.backend`, then saves state.
9. Sends a success notification and prints the path.

### `next` and `prev` Wrappers

`next` and `prev` simply call `step` with `+1` or `-1`:

```rust
pub fn next() -> Result<()> {
    step(1) 
}

pub fn prev() -> Result<()> {
    step(-1) 
}
```

Sources: [src/wall/mod.rs:49-56]()

```mermaid
graph TD
  Call["next() / prev()"] --> Step["step(delta)"]
  Step["step(delta)"] --> LoadCfg["Config::load()"]
  Step["step(delta)"] --> LoadState["State::load()"]
  Step["step(delta)"] --> ListImg["list_images()"]
  Step["step(delta)"] --> FindIdx["find current index"]
  Step["step(delta)"] --> ComputeNext["compute next index"]
  Step["step(delta)"] --> ChooseBackend["choose backend"]
  Step["step(delta)"] --> CallBackend["backend::set()"]
  Step["step(delta)"] --> CallTheme["theme::apply()"]
  Step["step(delta)"] --> UpdateState["update State"]
  Step["step(delta)"] --> SaveState["State::save()"]
  Step["step(delta)"] --> Notify["notification_success()"]
```

This diagram illustrates the end-to-end flow for `next`/`prev` operations.  
Sources: [src/wall/mod.rs:26-47](), [src/theme.rs:29-55](), [src/notifications.rs:16-33]()

---

## Starting Wallpaper on Session Start

Sources: [src/wall/mod.rs:58-88](), [src/session.rs:1-29](), [src/wall/backend.rs:1-17](), [src/theme.rs:29-55]()

### `start`: Initialize Wallpaper and Theme

`start` is intended to be called at session start, and chooses a wallpaper based on existing state or the first image:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:58-88]()

Behavior:

- Loads config and state.
- Lists images as in other operations.
- Chooses `path` as:
  - The previously used wallpaper if it is still present in `images`.
  - Otherwise the first wallpaper in the list.
- Chooses backend as `state.backend` if set, otherwise `cfg.backend`.
- Applies the wallpaper via `backend::set`.
- Applies theming via `theme::apply`.
- Updates and saves state.
- Sends a success notification `"Rice successfully started"`.

### Session Integration

The session startup logic triggers `wall::start` after launching configured applications:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:16-29]()

```mermaid
graph TD
  SessStart["session::start()"] --> LoadCfg["Config::load()"]
  SessStart["session::start()"] --> LaunchApps["spawn session.exec"]
  LaunchApps["spawn session.exec"] --> WallStart["wall::start()"]
  WallStart["wall::start()"] --> ListImg["list_images()"]
  WallStart["wall::start()"] --> ChoosePath["select wallpaper"]
  WallStart["wall::start()"] --> BackendSet["backend::set()"]
  WallStart["wall::start()"] --> ThemeApply["theme::apply()"]
  WallStart["wall::start()"] --> SaveState["State::save()"]
```

This diagram shows how wallpaper initialization fits into session startup.  
Sources: [src/session.rs:16-29](), [src/wall/mod.rs:58-88]()

---

## Backends: Applying the Wallpaper

Sources: [src/wall/backend.rs:1-24](), [src/cmd.rs:1-18]()

### `backend::set`: Backend-Specific Wallpaper Application

The `set` function dispatches to the appropriate external command depending on the backend string:

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:5-17]()

Behavior summary:

| Backend value | Behavior                                                                 |
|---------------|--------------------------------------------------------------------------|
| `"hyprpaper"` | Runs `hyprctl hyprpaper wallpaper "eDP-1, {img_path}"`.                  |
| `"swww"`      | Runs `swww img {img_path}`.                                             |
| `"none"`      | Does nothing and returns `Ok(())`.                                      |
| other         | Returns an error: `unkown backend {backend}`.                           |

Sources: [src/wall/backend.rs:5-17](), [src/cmd.rs:3-17]()

The `cmd::run` helper:

- Spawns the given `bin` with `args`.
- Returns an error if the process fails to start or if the exit status is non-success.

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:3-17]()

`backend::toggle` currently has an empty implementation:

```rust
pub fn toggle(state: &State, cfg: &Config) -> Result<()> {
    Ok(())
}
```

Sources: [src/wall/backend.rs:19-22]()

---

## Theme Integration and Bar Restart

Sources: [src/theme.rs:1-55](), [src/bar.rs:1-27](), [src/config.rs:15-24](), [src/wall/mod.rs:32-47](), [src/wall/mod.rs:73-88]()

### Theme Configuration

The `Theme` struct defines how theming is applied:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Theme {
    enable: bool,
    command: String,
    args: Option<Vec<String>>
}
```

Sources: [src/theme.rs:7-13]()

Default implementation:

```rust
impl Default for Theme {
    fn default() -> Self {
        Self {
            enable: true,
            command: "wallust".into(),
            args: None,
        }
    }
}
```

Sources: [src/theme.rs:15-22]()

Relevant bar configuration:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}
```

Sources: [src/bar.rs:5-11]()

### `theme::apply`: Running Theme Command on Wallpaper

`apply` uses the configured theme command to process the current wallpaper:

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Sources: [src/theme.rs:24-55]()

Behavior:

- If `cfg.theme.enable` is `false`, theming is skipped.
- Expands any leading `~` in the wallpaper path via `paths::expand_tilde`.
- Converts the path to UTF-8, failing if not valid.
- Builds arguments as:
  - `["run", "<wallpaper_path>"]` plus any extra entries from `cfg.theme.args`.
- Executes the theme command using `cmd::run`.
- If `cfg.bar.restart_on_theme` is `true`, calls `bar::restart(cfg)`.

### Bar Restart

`bar::restart`:

- Kills existing bar processes by `pkill <bar.command>`.
- Spawns a new bar process.

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:19-27]()

```mermaid
graph TD
  WallChange["wallpaper changed"] --> ThemeApply["theme::apply()"]
  ThemeApply["theme::apply()"] --> CheckEnable["check theme.enable"]
  CheckEnable["check theme.enable"] --> RunCmd["cmd::run(theme.command)"]
  RunCmd["cmd::run(theme.command)"] --> CheckBar["check bar.restart_on_theme"]
  CheckBar["check bar.restart_on_theme"] --> BarRestart["bar::restart()"]
```

This diagram illustrates how theme application is chained to wallpaper changes and optionally triggers bar restart.  
Sources: [src/theme.rs:24-55](), [src/bar.rs:19-27]()

---

## Notifications on Wallpaper Operations

Sources: [src/notifications.rs:1-39](), [src/wall/mod.rs:39-47](), [src/wall/mod.rs:81-87]()

Wallpaper operations use `notification_success` to inform the user:

- In `step`, the message is `"Success", "Wallpaper and colors saved and set"`.
- In `start`, the message is `"Success", "Rice successfully started"`.

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:16-29](), [src/wall/mod.rs:39-47](), [src/wall/mod.rs:81-87]()

Error notifications are also available via `notification_error`, though not currently used by the wallpaper code.  
Sources: [src/notifications.rs:31-39]()

---

## Data Model and Behavior Summary

### Data Structures

| Type            | Fields                        | Purpose                                          |
|----------------|-------------------------------|--------------------------------------------------|
| `Config`       | `wallpaper_dir`, `backend`, `sort`, `extensions`, `theme`, `bar`, `session`, `notifications` | Global configuration.           |
| `State`        | `wallpaper`, `backend`        | Persist current wallpaper and backend.           |
| `Theme`        | `enable`, `command`, `args`   | Theme engine configuration.                      |
| `Bar`          | `restart_on_theme`, `command` | Bar restart behavior on theme changes.           |

Sources: [src/config.rs:15-24](), [src/state.rs:8-14](), [src/theme.rs:7-13](), [src/bar.rs:5-11]()

### Behavior Overview

| Operation       | Main Functions                                         | Side Effects                                             |
|-----------------|--------------------------------------------------------|----------------------------------------------------------|
| `wall next`     | `wall::next` → `step(1)`                               | Changes wallpaper, runs backend, applies theme, saves state, notifies. |
| `wall prev`     | `wall::prev` → `step(-1)`                              | Same as `next` but cycles backward.                      |
| `wall start`    | `wall::start`                                          | Sets initial wallpaper, applies theme, saves state, notifies. |
| Backend apply   | `backend::set`                                         | Runs backend-specific command to set wallpaper.          |
| Theme apply     | `theme::apply`                                         | Runs theme command and optionally restarts the bar.      |
| State persist   | `State::save` / `State::load`                          | Reads/writes `state.json`.                               |

Sources: [src/wall/mod.rs:26-47](), [src/wall/mod.rs:58-88](), [src/wall/backend.rs:5-17](), [src/theme.rs:24-55](), [src/state.rs:27-62]()

---

## Sequence Diagram: `wall next` End-to-End

```mermaid
sequenceDiagram
  autonumber
  participant U as actor User
  participant CLI as boundary CLI
  participant Main as control main()
  participant Wall as control wall::step
  participant Cfg as entity Config
  participant St as entity State
  participant FS as entity Filesystem
  participant BE as control backend::set
  participant Th as control theme::apply
  participant Bar as control bar::restart
  participant Notif as boundary Notifications

  U->>+CLI: Invoke "rice wall next"
  CLI->>+Main: Cli::parse()
  Main->>+Wall: wall::next() → step(1)
  Wall->>+Cfg: Config::load()
  Cfg-->>-Wall: Config
  Wall->>+St: State::load()
  St-->>-Wall: State
  Wall->>+FS: list_images(cfg.wallpaper_dir)
  FS-->>-Wall: Vec<PathBuf>
  Wall->>Wall: compute current index
  Wall->>Wall: compute next index
  Wall->>Wall: choose backend (state or config)
  Wall->>+BE: backend::set(path, backend)
  BE->>+FS: cmd::run(backend command)
  FS-->>-BE: status
  BE-->>-Wall: Result
  Wall->>+Th: theme::apply(path, cfg)
  Th->>+FS: cmd::run(theme.command)
  FS-->>-Th: status
  Th->>+Bar: bar::restart(cfg)? (if restart_on_theme)
  Bar->>+FS: pkill and spawn bar
  FS-->>-Bar: status
  Bar-->>-Th: Result
  Th-->>-Wall: Result
  Wall->>+St: State::save()
  St-->>-Wall: Result
  Wall->>+Notif: notification_success(...)
  Notif-->>-Wall: shown
  Wall-->>-Main: Ok
  Main-->>-CLI: exit 0
  CLI-->>-U: command finished
```

This sequence diagram illustrates the full path from a user invoking `rice wall next` to the system updating the wallpaper, applying theme, restarting bar if configured, saving state, and notifying the user.  
Sources: [src/main.rs:11-23](), [src/cli.rs:13-27](), [src/wall/mod.rs:26-47](), [src/wall/backend.rs:5-17](), [src/theme.rs:24-55](), [src/bar.rs:19-27](), [src/notifications.rs:16-29]()

---

## Conclusion

The wallpaper management and backend system in `rice` combines configuration, persistent state, file discovery, backend-specific commands, theming, and notifications into a cohesive pipeline. `wall::step` and `wall::start` form the core public API for wallpaper operations, while `backend::set` and `theme::apply` encapsulate the integration with external tools. Persistent state ensures continuity across sessions, and bar restart behavior is tied to theme application for a synchronized desktop look. All behavior is explicitly driven by the `Config` and `State` models, keeping the system predictable and straightforward to extend.  
Sources: [src/wall/mod.rs:1-103](), [src/wall/backend.rs:1-24](), [src/config.rs:15-48](), [src/state.rs:8-62](), [src/theme.rs:7-55](), [src/bar.rs:5-27]()

---

<a id="page-theme-and-bar"></a>

## Theme Application and Bar Control

**Related Files**:
- `src/theme.rs`
- `src/bar.rs`
- `src/config.rs`
- `examples/config.toml`
- `src/cmd.rs`

**Related Pages**:
- [Wallpaper Management and Backends](#page-wall-management)
- [External Command Execution and Notifications](#page-command-execution)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/cli.rs](https://github.com/Cody-will/rice/blob/master/src/cli.rs)
- [README.md](https://github.com/Cody-will/rice/blob/master/README.md)
</details>

# Theme Application and Bar Control

## Introduction

The theme application and bar control subsystem in `rice` coordinates wallpaper-driven theming (via an external theme generator) with restarting the status bar process when theme changes occur. It is primarily responsible for invoking the theme tool (default: `wallust`) when wallpapers change and, optionally, restarting the configured bar (default: `waybar`) to pick up the new theme.  
Sources: [src/theme.rs:1-34](), [src/bar.rs:1-22](), [src/config.rs:1-22](), [README.md:1-54]()

This subsystem is tightly integrated with wallpaper management, configuration loading, and session startup. Wallpaper actions (`rice wall next|prev|start`) apply the theme and, depending on configuration, control the bar lifecycle. Session startup (`rice session start`) ultimately triggers a wallpaper start, which cascades into theme and bar handling.  
Sources: [src/wall/mod.rs:1-74](), [src/session.rs:18-29](), [src/main.rs:9-27]()

---

## Architecture Overview

Sources: [src/theme.rs](), [src/bar.rs](), [src/config.rs](), [src/wall/mod.rs](), [src/cmd.rs](), [src/session.rs](), [src/main.rs]()

At a high level:

- `Config.theme` controls whether and how the external theme command is invoked when wallpaper changes.  
- `Theme::apply` runs the theme command with the current wallpaper path and optional extra arguments.  
- `Config.bar.restart_on_theme` determines whether the bar is restarted after theme application.  
- `bar::restart` stops the current bar process and starts a new one.  
- `wall` commands (`next`, `prev`, `start`) call `theme::apply` and then update `State`.  
- `session::start` runs configured applications and then delegates to `wall::start`, indirectly driving theme and bar handling.

### High-Level Flow

```mermaid
graph TD
  A["User command"] --> B["CLI parse"]
  B["CLI parse"] --> C["Wall action"]
  B["CLI parse"] --> D["Session start"]
  C["Wall action"] --> E["Config.load"]
  C["Wall action"] --> F["State.load"]
  C["Wall action"] --> G["List images"]
  C["Wall action"] --> H["backend::set"]
  C["Wall action"] --> I["theme::apply"]
  D["Session start"] --> E2["Config.load"]
  D["Session start"] --> J["Spawn session apps"]
  D["Session start"] --> K["wall::start"]
  I["theme::apply"] --> L["cmd::run theme cmd"]
  I["theme::apply"] --> M["bar::restart?"]
  M["bar::restart?"] --> N["cmd::run pkill bar"]
  M["bar::restart?"] --> O["spawn bar cmd"]
```

Sources: [src/cli.rs:5-32](), [src/main.rs:9-27](), [src/wall/mod.rs:1-74](), [src/theme.rs:20-44](), [src/bar.rs:18-27](), [src/session.rs:18-29](), [src/cmd.rs:3-17]()

---

## Configuration Model

Sources: [src/config.rs:1-34](), [src/theme.rs:1-22](), [src/bar.rs:1-18](), [src/session.rs:1-16](), [src/notifications.rs:1-19]()

`Config` aggregates all user-configurable aspects including theme and bar behavior. It is loaded from `~/.config/rice/config.toml`, which is created from a built-in default if missing. `~` in paths is expanded.  
Sources: [src/config.rs:1-32](), [src/paths.rs:28-54](), [README.md:56-94]()

### Config Structure

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:13-22]()

`Theme`, `Bar`, `Session`, and `Notifications` each provide `Default` implementations, used when fields are missing from the config file.  
Sources: [src/theme.rs:8-22](), [src/bar.rs:8-18](), [src/session.rs:8-16](), [src/notifications.rs:7-19]()

### Theme Configuration

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Theme {
    enable: bool,
    command: String,
    args: Option<Vec<String>>
}
```

- `enable`: Whether theme application is performed. Default: `true`.  
- `command`: Executable to run for theming. Default: `"wallust"`.  
- `args`: Optional additional arguments passed after the default arguments. Default: `None`.  

Sources: [src/theme.rs:1-22]()

### Bar Configuration

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}
```

- `restart_on_theme`: Whether to restart the bar after theme application. Default: `true`.  
- `command`: Bar executable name. Default: `"waybar"`.  

Sources: [src/bar.rs:1-18]()

### Session and Notifications (Context)

While not directly part of theme logic, session and notifications influence where theme and bar control sit in the broader lifecycle.

```rust
pub struct Session {
    pub exec: Vec<String>,
}
```

`Session::default` includes `waybar`, `swaync`, and `discord` as startup applications.  
Sources: [src/session.rs:5-16]()

```rust
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}
```

Default: success off, error on.  
Sources: [src/notifications.rs:5-19]()

### Configuration-Related Diagram

```mermaid
graph TD
  A["Config"] --> B["Theme"]
  A["Config"] --> C["Bar"]
  A["Config"] --> D["Session"]
  A["Config"] --> E["Notifications"]
  A["Config"] --> F["Wallpaper dir"]
  A["Config"] --> G["Backend"]
  A["Config"] --> H["Sort / ext"]
```

Sources: [src/config.rs:13-22](), [src/theme.rs:8-22](), [src/bar.rs:8-18](), [src/session.rs:5-16](), [src/notifications.rs:5-19]()

### Summary Table

| Component      | Field                | Type                  | Default                         | Description                                                                 |
|----------------|----------------------|-----------------------|---------------------------------|-----------------------------------------------------------------------------|
| `Config`       | `theme`             | `Theme`               | `Theme::default()`             | Controls external theme command behavior.                                   |
| `Config`       | `bar`               | `Bar`                 | `Bar::default()`               | Controls bar restart behavior and command.                                  |
| `Theme`        | `enable`            | `bool`                | `true`                         | Enables or disables theme application.                                      |
| `Theme`        | `command`           | `String`              | `"wallust"`                    | Executable used to generate/apply theme.                                    |
| `Theme`        | `args`              | `Option<Vec<String>>` | `None`                         | Extra arguments appended to default theme arguments.                        |
| `Bar`          | `restart_on_theme`  | `bool`                | `true`                         | Triggers bar restart after theme application.                               |
| `Bar`          | `command`           | `String`              | `"waybar"`                     | Bar executable name used for pkill and spawn.                               |

Sources: [src/config.rs:13-22](), [src/theme.rs:8-22](), [src/bar.rs:8-18]()

---

## Theme Application Logic

Sources: [src/theme.rs](), [src/config.rs](), [src/cmd.rs](), [src/wall/mod.rs]()

`theme::apply` is the central function responsible for invoking the theme command with the current wallpaper and coordinating optional bar restart.

### `Theme` Defaults

```rust
impl Default for Theme {
    fn default() -> Self {
        Self {
            enable: true,
            command: "wallust".into(),
            args: None,
        }
    }
}
```

This ensures that if the config omits theme settings, `rice` will still attempt to run `wallust` and apply bar restarts according to `Bar` defaults.  
Sources: [src/theme.rs:14-22]()

### `apply` Function Behavior

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Sources: [src/theme.rs:24-44]()

Key points:

1. **Enable Check**  
   If `cfg.theme.enable` is `false`, the function exits early without doing anything.  
   Sources: [src/theme.rs:24-27]()

2. **Path Normalization**  
   The incoming `path` is passed through `paths::expand_tilde`. While typical wallpaper paths are absolute and unlikely to contain `~`, this ensures consistency with how config paths are handled elsewhere.  
   Sources: [src/theme.rs:29](), [src/paths.rs:39-54]()

3. **UTF-8 Validation**  
   The wallpaper path must be representable as UTF-8 for the external command; otherwise, an error is generated.  
   Sources: [src/theme.rs:31-33]()

4. **Argument Construction**  
   - Start with `["run", "<wallpaper_path>"]`.  
   - Append any extra arguments from `cfg.theme.args`.  
   - Convert owned `String` values into `&str` slices for `cmd::run`.  
   Sources: [src/theme.rs:35-41]()

5. **Command Execution**  
   `cmd::run` is used to execute the theme command (`cfg.theme.command`) with the constructed arguments.  
   Sources: [src/theme.rs:41-42](), [src/cmd.rs:3-17]()

6. **Bar Restart**  
   If `cfg.bar.restart_on_theme` is `true`, `bar::restart(cfg)` is called after the theme command completes successfully.  
   Sources: [src/theme.rs:42-44](), [src/bar.rs:20-27]()

### Theme Application Sequence Diagram

```mermaid
sequenceDiagram
  autonumber
  participant W as control Wall
  participant C as control Config
  participant T as control Theme
  participant P as control Paths
  participant X as control Cmd
  participant B as control Bar

  W->>+C: Load Config
  C-->>-W: Config instance
  W->>+T: apply(path, &cfg)
  T->>T: Check cfg.theme.enable
  alt Theme disabled
    T-->>-W: Ok (no-op)
  else Theme enabled
    T->>+P: expand_tilde(path)
    P-->>-T: PathBuf
    T->>T: to_str (UTF-8 check)
    T->>T: Build ["run", img, extra...]
    T->>+X: run(cfg.theme.command, args)
    X-->>-T: Result
    T->>T: Check cfg.bar.restart_on_theme
    alt Restart bar
      T->>+B: restart(&cfg)
      B-->>-T: Result
    end
    T-->>-W: Ok
  end
```

Sources: [src/theme.rs:24-44](), [src/cmd.rs:3-17](), [src/bar.rs:20-27](), [src/paths.rs:39-54]()

---

## Bar Control Logic

Sources: [src/bar.rs](), [src/theme.rs](), [src/config.rs]()

Bar control is encapsulated in the `Bar` struct and the `bar::restart` function.

### `Bar` Defaults

```rust
impl Default for Bar {
    fn default() -> Self {
        Self {
            restart_on_theme: true,
            command: "waybar".into(),
        }
    } 
}
```

This ensures that in the absence of explicit configuration, bar restarts are enabled and the bar command is `waybar`.  
Sources: [src/bar.rs:10-18]()

### `restart` Implementation

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:20-27]()

Behavior:

1. **Terminate Existing Bar**  
   `pkill <bar_command>` is executed via `cmd::run`. If it fails or returns a non-zero status, the function returns an error.  
   Sources: [src/bar.rs:20-21](), [src/cmd.rs:3-17]()

2. **Spawn New Bar Process**  
   A new process is spawned using `std::process::Command::new(&cfg.bar.command).spawn()`. Errors are wrapped with context indicating which command failed to start.  
   Sources: [src/bar.rs:21-24]()

3. **Return Success**  
   On success, `Ok(())` is returned.  
   Sources: [src/bar.rs:24-27]()

### Bar Restart Flow Diagram

```mermaid
graph TD
  A["Theme.apply"] --> B["Check restart_on_theme"]
  B["Check restart_on_theme"] --> C["bar::restart"]
  C["bar::restart"] --> D["cmd::run pkill"]
  C["bar::restart"] --> E["spawn bar cmd"]
```

Sources: [src/theme.rs:42-44](), [src/bar.rs:20-27](), [src/cmd.rs:3-17]()

---

## Integration with Wallpaper Management

Sources: [src/wall/mod.rs](), [src/wall/backend.rs](), [src/config.rs](), [src/state.rs](), [src/notifications.rs]()

Theme application and bar control are triggered by wallpaper actions in `wall::step` and `wall::start`.

### Image Listing and Sorting

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
     Ok(images)
}
```

Sources: [src/wall/mod.rs:77-98](), [src/config.rs:34-42]()

`cfg.is_valid_img` checks the extension against `Config.extensions`.  
Sources: [src/config.rs:34-42]()

### Stepping Between Wallpapers

```rust
fn step(delta: isize) -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;
    let n = images.len() as isize;

    let idx = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().position(|p| p == cur))
        .unwrap_or(0) as isize;

    let next = (idx + delta).rem_euclid(n) as usize;
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str());

    backend::set(&images[next], backend)?;
    theme::apply(&images[next], &cfg)?;
    state.wallpaper = Some(images[next].clone());
    state.backend = Some(backend.to_string());
    state.save()?;
    notification_success("Success", "Wallpaper and colors saved and set");
    println!("{}", images[next].display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:100-124]()

Flow:

1. Load `Config` and `State`.  
2. Build and sort the list of wallpaper images.  
3. Determine current index from state; default to `0` if none.  
4. Compute next index using `rem_euclid`, allowing wrap-around.  
5. Resolve backend (`state.backend` or `cfg.backend`).  
6. Set wallpaper via `backend::set`.  
7. Apply theme via `theme::apply`, which might restart the bar.  
8. Update and save `State` with new wallpaper and backend.  
9. Send success notification and print wallpaper path.  

The `next` and `prev` public functions simply call `step(1)` and `step(-1)` respectively.  
Sources: [src/wall/mod.rs:126-134]()

### Start on Session or Manual Call

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:136-160]()

This is used both for `rice wall start` and via `session::start`. It selects the last used wallpaper (if still present), otherwise the first in the list, and runs the same backend + theme + bar logic.

### Backend Setting

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:5-16]()

While backend choice is not directly part of theme logic, it determines which wallpaper is active when `theme::apply` runs.

### Wallpaper–Theme–Bar Flow Diagram

```mermaid
graph TD
  A["wall::next/prev"] --> B["step(delta)"]
  B["step(delta)"] --> C["Config.load"]
  B["step(delta)"] --> D["State.load"]
  B["step(delta)"] --> E["list_images"]
  B["step(delta)"] --> F["Compute index"]
  B["step(delta)"] --> G["backend::set"]
  B["step(delta)"] --> H["theme::apply"]
  H["theme::apply"] --> I["bar::restart?"]
  B["step(delta)"] --> J["Update State"]
  B["step(delta)"] --> K["Save State"]
  B["step(delta)"] --> L["Notify success"]
```

Sources: [src/wall/mod.rs:77-124](), [src/theme.rs:24-44](), [src/bar.rs:20-27](), [src/wall/backend.rs:5-16](), [src/notifications.rs:21-36]()

---

## CLI and Session Integration

Sources: [src/main.rs](), [src/cli.rs](), [src/session.rs](), [README.md]()

### CLI Entry Points

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

Sources: [src/main.rs:9-27]()

Relevant commands:

- `rice wall next|prev|start` → triggers wallpaper change, theme apply, and optional bar restart.  
- `rice bar restart` → directly restarts the bar using current config.  
- `rice session start` → starts configured apps and then calls `wall::start`.  

Command structures:

```rust
#[derive(Subcommand)]
pub enum Command {
    Wall { #[command(subcommand)] action: WallAction },
    Bar { #[command(subcommand)] action: BarAction },
    Session { #[command(subcommand)] action: SessionAction },
}
```

Sources: [src/cli.rs:13-26]()

### Session Startup

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:18-29]()

After spawning all configured session executables, `session::start` calls `wall::start`, which then:

- Sets the wallpaper.  
- Applies the theme.  
- Optionally restarts the bar.  

### CLI-Level Diagram

```mermaid
graph TD
  A["User CLI"] --> B["Cli::parse"]
  B["Cli::parse"] --> C["Command::Wall"]
  B["Cli::parse"] --> D["Command::Bar"]
  B["Cli::parse"] --> E["Command::Session"]

  C["Command::Wall"] --> F["wall::next/prev/start"]
  D["Command::Bar"] --> G["bar::restart"]
  E["Command::Session"] --> H["session::start"]
  H["session::start"] --> I["wall::start"]
```

Sources: [src/cli.rs:13-32](), [src/main.rs:9-27](), [src/session.rs:18-29](), [src/wall/mod.rs:136-160](), [src/bar.rs:20-27]()

---

## Command Execution Abstraction

Sources: [src/cmd.rs](), [src/theme.rs](), [src/bar.rs](), [src/wall/backend.rs]()

`cmd::run` is a small wrapper around `std::process::Command` that standardizes how external commands are invoked and how errors are reported.

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:3-17]()

Used by:

- `theme::apply` for the theme command.  
- `bar::restart` to call `pkill`.  
- `wall::backend::set` for wallpaper backends.  

Table of usages:

| Caller              | Binary           | Arguments Shape                                  |
|---------------------|------------------|--------------------------------------------------|
| `theme::apply`      | `cfg.theme.command` | `["run", "<image>", extra...]`                |
| `bar::restart`      | `"pkill"`        | `[&cfg.bar.command]`                             |
| `backend::set`      | `"hyprctl"`      | `["hyprpaper", "wallpaper", "eDP-1, <img>"]`     |
| `backend::set`      | `"swww"`         | `["img", "<img>"]`                               |

Sources: [src/theme.rs:35-42](), [src/bar.rs:20-21](), [src/wall/backend.rs:5-16]()

---

## Notifications and State (Context)

Sources: [src/notifications.rs](), [src/state.rs](), [src/wall/mod.rs]()

While not directly configuring theme or bar behavior, notifications and state persist and expose the outcomes of wallpaper–theme–bar operations.

### Notifications

`notification_success` is called after successful wallpaper + theme application and on successful start, using fixed app name and icons.

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:21-32]()

Used in:

- `step`: `"Wallpaper and colors saved and set"`.  
- `start`: `"Rice successfully started"`.  

Sources: [src/wall/mod.rs:120-122](), [src/wall/mod.rs:156-158]()

### State Persistence

`State` tracks the current wallpaper and backend across invocations.

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:7-15]()

`State::save` writes to `~/.cache/rice/state.json`, ensuring the directory exists.  
Sources: [src/state.rs:29-48](), [src/paths.rs:33-36](), [src/paths.rs:28-31]()

`wall::step` and `wall::start` both update state after calling `backend::set` and `theme::apply`.  
Sources: [src/wall/mod.rs:112-120](), [src/wall/mod.rs:150-156]()

---

## Summary

Theme application and bar control in `rice` are centered around the `Theme` and `Bar` configuration structures, the `theme::apply` function, and the `bar::restart` routine. Whenever wallpapers are changed—via `wall::next`, `wall::prev`, or `wall::start`, including when invoked from `session::start`—the system:

1. Selects and sets the appropriate wallpaper using the configured backend.  
2. Optionally runs the external theme command (default `wallust`) with the current wallpaper, plus any configured extra arguments.  
3. Optionally restarts the bar (default `waybar`) to reflect the new theme, controlled by `restart_on_theme`.  
4. Persists the resulting wallpaper and backend state and emits success notifications.

All behavior is driven by `Config` loaded from `config.toml`, with sensible defaults applied when fields are missing. Command execution is funneled through a shared helper (`cmd::run`), and the integration with CLI, session startup, and notifications is explicit in the Rust modules described above.  
Sources: [src/theme.rs:14-44](), [src/bar.rs:10-27](), [src/wall/mod.rs:77-160](), [src/config.rs:13-32](), [src/session.rs:18-29](), [src/cmd.rs:3-17](), [src/notifications.rs:21-32](), [src/state.rs:7-15]()

---

<a id="page-session-startup"></a>

## Session Startup Workflow

**Related Files**:
- `src/session.rs`
- `src/config.rs`
- `examples/config.toml`
- `src/wall/mod.rs`

**Related Pages**:
- [CLI Usage and Hyprland Integration](#page-cli-usage)
- [Configuration and State Management](#page-config-and-state)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [README.md](https://github.com/Cody-will/rice/blob/master/README.md)
</details>

# Session Startup Workflow

## Introduction

The session startup workflow in `rice` is responsible for launching user-defined session programs and initializing the wallpaper and theme when a Hyprland session starts. It is triggered via the CLI subcommand `rice session start`, which is typically wired into Hyprland’s startup hook. The workflow coordinates configuration loading, process spawning, and wallpaper initialization.  
Sources: [src/session.rs:1-27](), [src/main.rs:9-27](), [README.md:1-36]()

The implementation spans multiple modules: `session` drives program startup; `config` loads `config.toml`; `wall` sets the wallpaper and theme; `paths` resolves configuration paths; `state` persists wallpaper/backend state; and `cmd` executes external commands. Together they provide a declarative and reproducible session startup behavior.  
Sources: [src/session.rs:1-27](), [src/config.rs:1-41](), [src/wall/mod.rs:1-88](), [src/paths.rs:1-73](), [src/state.rs:1-63](), [src/cmd.rs:1-15]()

---

## High-Level Flow: `rice session start`

When the user (or Hyprland) runs `rice session start`, the following sequence occurs:

1. CLI parses the `session start` command.
2. `main` dispatches to `session::start()`.
3. `session::start()` loads `Config`.
4. All commands listed in `cfg.session.exec` are spawned.
5. `session::start()` calls `wall::start()` to initialize wallpaper, theme, and bar (indirectly).
6. `wall::start()` uses `Config` and `State` to determine and apply the active wallpaper/backend, update state, and notify the user.  
Sources: [src/main.rs:9-27](), [src/session.rs:1-27](), [src/wall/mod.rs:1-88]()

### Sequence diagram

```mermaid
sequenceDiagram
autonumber
participant U as User/Hyprland
participant CLI as rice CLI
participant Main as main.rs
participant Sess as session::start
participant Cfg as Config::load
participant Wall as wall::start
participant State as State::load
participant FS as FileSystem

U->>+CLI: rice session start
CLI->>+Main: parse() result
Main->>+Sess: SessionAction::Start
Sess->>+Cfg: load()
Cfg->>+FS: read/write config.toml
FS-->>-Cfg: config data
Cfg-->>-Sess: Config
loop for each exec
  Sess->>+FS: spawn(exec)
  FS-->>-Sess: Child process
end
Sess->>+Wall: start()
Wall->>+Cfg: load()
Cfg-->>-Wall: Config
Wall->>+State: load()
State->>+FS: read state.json
FS-->>-State: state or default
State-->>-Wall: State
Wall->>+FS: read wallpaper_dir
FS-->>-Wall: image list
Wall->>+FS: backend + theme cmds
FS-->>-Wall: success
Wall->>+State: save()
State->>+FS: write state.json
FS-->>-State: success
State-->>-Wall: ()
Wall-->>-Sess: ()
Sess-->>-Main: ()
Main-->>-CLI: Ok
CLI-->>-U: exit 0
```

Sources: [src/main.rs:9-27](), [src/session.rs:14-27](), [src/config.rs:19-41](), [src/wall/mod.rs:1-88](), [src/state.rs:24-63]()

---

## Components Overview

### Key modules and responsibilities

| Component        | Responsibility during session start                                      | Sources |
|-----------------|---------------------------------------------------------------------------|---------|
| `main`          | CLI dispatch to `session::start()`                                       | [src/main.rs:9-27]() |
| `cli`           | Defines `Session` subcommand and `Start` action                          | [src/cli.rs:1-34]() |
| `session`       | Orchestrates config loading, process spawning, and wallpaper start       | [src/session.rs:1-27]() |
| `config`        | Loads and parses `config.toml`, including `session` section              | [src/config.rs:1-41]() |
| `wall`          | Chooses & applies wallpaper, theme, backend, and updates state           | [src/wall/mod.rs:1-88]() |
| `paths`         | Resolves config/state file locations and expands `~`                     | [src/paths.rs:1-73]() |
| `state`         | Loads and saves `state.json` (wallpaper & backend)                       | [src/state.rs:1-63]() |
| `cmd`           | Runs external commands with error handling                               | [src/cmd.rs:1-15]() |
| `bar`           | Restarts bar when theme is applied (indirectly via `wall::start`)       | [src/bar.rs:1-27](), [src/theme.rs:25-40]() |

---

## CLI Entry and Dispatch

### CLI definition

The CLI surface for session startup is defined in `cli.rs`:

```rust
#[derive(Subcommand)]
pub enum Command {
    Wall {
        #[command(subcommand)]
        action: WallAction,
    },
    Bar {
        #[command(subcommand)]
        action: BarAction,
    },
    Session {
        #[command(subcommand)]
        action: SessionAction,
    },
}

#[derive(Subcommand)]
pub enum SessionAction {
    Start,
}
```

This establishes the `rice session start` command structure.  
Sources: [src/cli.rs:9-31]()

### Main dispatch

`main.rs` routes the parsed CLI command to the session module:

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

For `rice session start`, control flows directly to `session::start()`.  
Sources: [src/main.rs:9-27]()

### Hyprland integration

The README shows how Hyprland hooks into this command:

```lua
hl.on("hyprland.start", function()
  hl.exec_cmd(rice .. " session start")
end)
```

This ensures the session startup workflow runs automatically when Hyprland starts.  
Sources: [README.md:52-57]()

---

## Configuration Loading for Session Startup

### Config structure and defaults

The `Config` struct aggregates all configuration for the application, including session-related settings:

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

This is populated from `~/.config/rice/config.toml`, creating the file from an embedded default if missing.  
Sources: [src/config.rs:13-22]()

`Config::load()`:

1. Determines `config.toml` path via `paths::config_file()`.
2. Creates parent directory if needed.
3. Writes embedded default config if file does not exist.
4. Reads and deserializes TOML into `Config`.
5. Expands `~` in `wallpaper_dir`.  
Sources: [src/config.rs:24-41](), [src/paths.rs:27-39](), [src/paths.rs:55-73]()

### Session configuration model

The session portion is modeled by `Session`:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}

impl Default for Session {
    fn default() -> Self {
        Self {
            exec: vec!["waybar".into(), "swaync".into(), "discord".into()],
        }
    }
}
```

If `session.exec` is not specified in the config file, the session defaults to launching `waybar`, `swaync`, and `discord`.  
Sources: [src/session.rs:1-15]()

### Config file location and tilde expansion

`paths.rs` defines where configuration is stored and how `~` is handled:

- `config_dir()` → `~/.config/rice`
- `config_file()` → `~/.config/rice/config.toml`
- `expand_tilde()` replaces leading `~` or `~/...` using the user’s home directory.  
Sources: [src/paths.rs:21-39](), [src/paths.rs:55-73]()

`Config::load()` calls `paths::expand_tilde(&cfg.wallpaper_dir)` to normalize the wallpaper path before use.  
Sources: [src/config.rs:37-40]()

---

## Session Startup Logic

### `session::start()` behavior

The core of the session startup workflow is:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Steps:

1. Load `Config` from disk (creating it if needed).
2. Iterate through `cfg.session.exec`.
3. For each entry, spawn a new process via `std::process::Command::new(&exec).spawn()`.
4. Annotate any spawn failure with a descriptive error message.
5. After launching all session programs, call `wall::start()` to initialize wallpaper and theme.
6. Return success if all operations succeed.  
Sources: [src/session.rs:17-27](), [src/config.rs:24-41](), [src/wall/mod.rs:56-88]()

### Program spawning semantics

- Only the binary name (or command string) is specified; no arguments are included in the `exec` entries.
- Execution is asynchronous: processes are spawned and not awaited.
- Errors in spawning any configured program cause `session::start()` to return an error.  
Sources: [src/session.rs:17-25]()

### High-level session start flow diagram

```mermaid
graph TD
  A["User / Hyprland"] --> B["CLI parse"]
  B["CLI parse"] --> C["main dispatch"]
  C["main dispatch"] --> D["session::start"]
  D["session::start"] --> E["Config::load"]
  E["Config::load"] --> F["Read config.toml"]
  F["Read config.toml"] --> G["Config in memory"]
  G["Config in memory"] --> H["Loop exec list"]
  H["Loop exec list"] --> I["spawn each program"]
  I["spawn each program"] --> J["wall::start"]
  J["wall::start"] --> K["Wallpaper + theme"]
```

Sources: [src/main.rs:9-27](), [src/session.rs:17-27](), [src/config.rs:24-41](), [src/wall/mod.rs:56-88]()

---

## Wallpaper and Theme Initialization in Session Startup

After launching session programs, `session::start()` calls `wall::start()`. This ensures the visual environment (wallpaper, colors, bar) is initialized consistently on every session start.  
Sources: [src/session.rs:23-27]()

### Wallpaper list resolution

`wall::start()` begins by loading configuration and state and listing images:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Key behaviors:

- Uses `Config::load()` and `State::load()` to obtain current settings and previous wallpaper/backend.  
- Calls `list_images(&cfg)` to build the list of available wallpapers.  
- Chooses the current wallpaper:
  - If `state.wallpaper` is set and found in `images`, use that.
  - Otherwise, fall back to `images[0]`.  
- Chooses backend:
  - Prefer `state.backend` if set.
  - Otherwise, use `cfg.backend`.  
- Applies wallpaper and theme, updates state, saves to disk, sends a success notification, and prints the path.  
Sources: [src/wall/mod.rs:56-88](), [src/state.rs:1-63](), [src/config.rs:24-41]()

`list_images`:

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
     Ok(images)
}
```

It:

- Reads the configured wallpaper directory.
- Filters files by extension using `Config::is_valid_img`.
- Errors if no wallpapers are found.
- Optionally sorts by name when `cfg.sort == "name"`.  
Sources: [src/wall/mod.rs:1-32](), [src/config.rs:43-47]()

### Theme application and bar restart

`theme::apply` handles theme command execution and optional bar restart:

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Behavior:

- If `cfg.theme.enable` is `false`, it does nothing.
- Expands `~` in the wallpaper path.
- Converts the path to UTF-8 string.
- Builds argument list starting with `"run"` and the image path, then appends any extra args from `cfg.theme.args`.
- Runs the theme command (`cfg.theme.command`) via `cmd::run`.
- If `cfg.bar.restart_on_theme` is `true`, calls `bar::restart(cfg)` to restart the bar.  
Sources: [src/theme.rs:17-40](), [src/paths.rs:55-73](), [src/cmd.rs:1-15](), [src/bar.rs:18-27]()

`bar::restart`:

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

This kills existing bar processes and spawns a fresh one based on `cfg.bar.command`.  
Sources: [src/bar.rs:18-27]()

### State persistence

`State` tracks the last wallpaper and backend used:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

- `State::load()` reads `~/.cache/rice/state.json` if present, otherwise returns default (both `None`).  
- `State::save()` serializes to pretty JSON and writes back to `state.json`, creating parent directories as needed.  
Sources: [src/state.rs:7-16](), [src/state.rs:24-63](), [src/paths.rs:41-53]()

This allows `wall::start()` to restore the previous wallpaper/backend across sessions.  
Sources: [src/wall/mod.rs:56-75]()

### Backend selection and application

While the `session` module doesn’t call backends directly, `wall::start()` computes the effective backend and delegates to `backend::set`:

```rust
let backend = state.backend
    .as_deref()
    .unwrap_or(cfg.backend.as_str())
    .to_string();

backend::set(&path, &backend)?;
```

`backend::set`:

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

This ensures the session startup workflow applies the configured or previously used wallpaper backend.  
Sources: [src/wall/mod.rs:71-80](), [src/wall/backend.rs:1-16]()

### Flow diagram: Wallpaper path & backend resolution on session start

```mermaid
graph TD
  A["session::start"] --> B["wall::start"]
  B["wall::start"] --> C["Config::load"]
  B["wall::start"] --> D["State::load"]
  B["wall::start"] --> E["list_images"]
  E["list_images"] --> F["scan wallpaper_dir"]
  F["scan wallpaper_dir"] --> G["filter by ext"]
  G["filter by ext"] --> H["sort by name?"]
  D["State::load"] --> I["state.wallpaper"]
  I["state.wallpaper"] --> J["match in images"]
  J["match in images"] --> K["choose path"]
  D["State::load"] --> L["state.backend"]
  L["state.backend"] --> M["fallback to cfg.backend"]
  K["choose path"] --> N["backend::set"]
  M["fallback to cfg.backend"] --> N["backend::set"]
  N["backend::set"] --> O["theme::apply"]
  O["theme::apply"] --> P["bar::restart?"]
  P["bar::restart?"] --> Q["State::save"]
```

Sources: [src/session.rs:23-27](), [src/wall/mod.rs:1-32](), [src/wall/mod.rs:56-88](), [src/state.rs:24-63](), [src/wall/backend.rs:1-16](), [src/theme.rs:25-40](), [src/bar.rs:18-27]()

---

## Error Handling and Notifications

### Command execution errors

The generic command execution helper:

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Any non-zero status or failure to spawn returns an error. This affects:

- Theme application (`theme::apply`).
- Bar restart (`bar::restart`).
- Wallpaper backend setting (`backend::set`).  
Sources: [src/cmd.rs:1-15](), [src/theme.rs:33-39](), [src/bar.rs:18-27](), [src/wall/backend.rs:1-16]()

In `session::start()`, individual `exec` entries are started via `std::process::Command::new(exec).spawn()`, with context on errors:

```rust
.with_context(|| format!("failed to start {exec}"))?;
```

If any program fails to start, the entire `session::start()` returns an error.  
Sources: [src/session.rs:19-23]()

### Notifications

Notifications are implemented in `notifications.rs`, but during session startup the only notification used is from `wall::start()`:

```rust
notification_success("Success", "Rice successfully started");
```

The notification implementation uses `notify_rust` and always attempts to show a success notification with fixed icon and urgency.  
Sources: [src/wall/mod.rs:82-84](), [src/notifications.rs:16-40]()

The presence of the `notifications` field in `Config` suggests future configurability, but it is not currently used in `session::start()` or `wall::start()`.  
Sources: [src/config.rs:13-22](), [src/notifications.rs:5-15]()

---

## Data Model and Configuration Summary

### Session configuration fields

| Field             | Type              | Default                                | Used by                         | Sources |
|-------------------|-------------------|----------------------------------------|---------------------------------|---------|
| `session.exec`    | `Vec<String>`     | `["waybar", "swaync", "discord"]`      | `session::start()` loop         | [src/session.rs:1-15](), [src/config.rs:13-22]() |
| `wallpaper_dir`   | `PathBuf`         | From default config TOML               | `wall::list_images`, `Config`   | [src/config.rs:13-22](), [src/config.rs:24-41](), [src/wall/mod.rs:1-11]() |
| `backend`         | `String`          | From default config TOML               | Fallback backend for wallpaper  | [src/config.rs:13-22](), [src/wall/mod.rs:71-75]() |
| `sort`            | `String`          | From default config TOML               | Controls image sorting behavior | [src/config.rs:13-22](), [src/wall/mod.rs:24-32]() |
| `extensions`      | `Vec<String>`     | From default config TOML               | Valid wallpaper extensions      | [src/config.rs:13-22](), [src/config.rs:43-47](), [src/wall/mod.rs:11-21]() |
| `theme.enable`    | `bool`            | `true`                                 | Enables or disables theming     | [src/theme.rs:7-19](), [src/theme.rs:25-30]() |
| `theme.command`   | `String`          | `"wallust"`                            | Theme command binary            | [src/theme.rs:7-19](), [src/theme.rs:33-39]() |
| `theme.args`      | `Option<Vec<String>>` | `None`                            | Extra theme command arguments   | [src/theme.rs:7-19](), [src/theme.rs:31-38]() |
| `bar.restart_on_theme` | `bool`       | `true`                                 | Controls bar restart on theming | [src/bar.rs:7-16](), [src/theme.rs:37-40]() |
| `bar.command`     | `String`          | `"waybar"`                             | Bar process to restart          | [src/bar.rs:7-16](), [src/bar.rs:18-27]() |
| `notifications.on_success` | `bool`   | `false`                                | Not used by session startup     | [src/notifications.rs:5-15](), [src/config.rs:13-22]() |
| `notifications.on_error`   | `bool`   | `true`                                 | Not used by session startup     | [src/notifications.rs:5-15](), [src/config.rs:13-22]() |

---

## Class and Data Relationship Diagram

The following diagram summarizes how key structs relate to the session startup workflow.

```mermaid
graph TD
  Cfg["Config"] --> Sess["Session"]
  Cfg["Config"] --> Theme["Theme"]
  Cfg["Config"] --> Bar["Bar"]
  Cfg["Config"] --> Notif["Notifications"]

  Sess["Session"] --> Exec["exec: Vec<String>"]

  State["State"] --> SWall["wallpaper: Option<PathBuf>"]
  State["State"] --> SBack["backend: Option<String>"]

  SessionStart["session::start"] --> Cfg
  SessionStart["session::start"] --> WallStart["wall::start"]

  WallStart["wall::start"] --> Cfg
  WallStart["wall::start"] --> State
  WallStart["wall::start"] --> Backend["backend::set"]
  WallStart["wall::start"] --> ThemeApply["theme::apply"]

  ThemeApply["theme::apply"] --> Theme
  ThemeApply["theme::apply"] --> BarRestart["bar::restart"]
  BarRestart["bar::restart"] --> Bar
```

Sources: [src/config.rs:13-22](), [src/session.rs:1-27](), [src/state.rs:7-16](), [src/theme.rs:7-19](), [src/bar.rs:7-16](), [src/wall/mod.rs:56-88]()

---

## Summary

The session startup workflow in `rice` is centered around the `rice session start` command, which is typically hooked into Hyprland’s startup sequence. It loads configuration, launches a list of user-defined session programs, and then initializes the visual environment by restoring or applying the wallpaper and theme, including an optional bar restart. State persistence allows the workflow to remember the last wallpaper and backend across restarts, while modular components (`config`, `wall`, `theme`, `bar`, `state`, `cmd`) keep responsibilities clearly separated.  
Sources: [src/main.rs:9-27](), [src/cli.rs:9-34](), [src/session.rs:1-27](), [src/wall/mod.rs:1-88](), [src/state.rs:1-63](), [README.md:1-36]()

---

<a id="page-config-and-state"></a>

## Configuration and State Management

**Related Files**:
- `src/config.rs`
- `examples/config.toml`
- `src/state.rs`
- `src/paths.rs`
- `src/wall/mod.rs`

**Related Pages**:
- [Architecture Overview](#page-arch-overview)
- [Wallpaper Management and Backends](#page-wall-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [README.md](https://github.com/Cody-will/rice/blob/master/README.md)
</details>

# Configuration and State Management

The `rice` project is a small Rust CLI used to orchestrate wallpapers, theming, bar management, and session startup on a Hyprland desktop. Configuration and state management provide the central mechanism for controlling behavior across these features: configuration defines user preferences and defaults, while state tracks the current wallpaper and backend across invocations. `Config` and `State` are persisted on disk using XDG-compliant paths. `Sources: [README.md:1-40](), [src/config.rs:1-29](), [src/state.rs:1-20](), [src/paths.rs:1-40](), [src/main.rs:1-25]()`  

Configuration is stored in `config.toml` under `~/.config/rice`, and runtime state in `state.json` under `~/.cache/rice`. Utility modules (`paths`, `cmd`) and feature modules (`wall`, `theme`, `bar`, `session`, `notifications`) all depend on these structures, forming a small but cohesive configuration and state layer. `Sources: [src/paths.rs:15-40](), [src/config.rs:31-56](), [src/state.rs:22-56](), [src/wall/mod.rs:73-121](), [src/session.rs:1-27]()`  

---

## Overview of Configuration and State Architecture

`Config` and `State` are central data structures that many modules depend on: wallpaper management (`wall`), theming (`theme`), bar control (`bar`), session startup (`session`), and notifications (`notifications`). They are loaded and saved using `paths` utilities to determine the correct filesystem locations. `Sources: [src/config.rs:8-26](), [src/state.rs:7-20](), [src/wall/mod.rs:73-121](), [src/theme.rs:1-30](), [src/bar.rs:1-22](), [src/session.rs:1-20]()`  

```mermaid
graph TD
  Main["main.rs"]
  Cli["Cli / Command"]
  Config["Config"]
  State["State"]
  Paths["paths.rs"]
  Wall["wall module"]
  Theme["theme module"]
  Bar["bar module"]
  Session["session module"]
  Notify["notifications"]
  Cmd["cmd helper"]

  Main --> Cli
  Main --> Wall
  Main --> Bar
  Main --> Session

  Wall --> Config
  Wall --> State
  Wall --> Theme
  Wall --> Notify

  Theme --> Config
  Theme --> Paths
  Theme --> Bar
  Theme --> Cmd

  Bar --> Config
  Bar --> Cmd

  Session --> Config
  Session --> Wall

  Config --> Paths
  State --> Paths

  Paths --> Config
  Paths --> State

  Wall --> Cmd
  Wall --> Paths

  Notify --> Cmd
```

This diagram shows how `Config` and `State` are shared among higher-level modules and how `paths` is used for locating config/state files. `Sources: [src/main.rs:1-24](), [src/cli.rs:1-33](), [src/config.rs:8-26](), [src/state.rs:7-20](), [src/paths.rs:15-40](), [src/wall/mod.rs:73-121](), [src/theme.rs:1-30](), [src/bar.rs:1-22](), [src/session.rs:1-27](), [src/notifications.rs:1-27](), [src/cmd.rs:1-16]()`  

---

## Filesystem Layout and Paths

### XDG directories and project paths

The `paths` module centralizes filesystem locations and directory creation for `rice`. It uses `directories::ProjectDirs` with the project name `"rice"` to resolve config and cache directories, ensuring `~/.config/rice` and `~/.cache/rice` are used on Linux. `Sources: [src/paths.rs:1-23]()`  

```mermaid
graph TD
  Call["Caller module"]
  Proj["project_dirs()"]
  CfgDir["config_dir()"]
  CacheDir["cache_dir()"]
  CfgFile["config_file()"]
  StateFile["state_file()"]
  Ensure["ensure_dir()"]

  Call --> Proj
  Proj --> CfgDir
  Proj --> CacheDir

  CfgDir --> CfgFile
  CacheDir --> StateFile

  Call --> CfgFile
  Call --> StateFile
  Call --> Ensure
```

This flow shows how callers obtain paths for the config and state files and ensure directories exist. `Sources: [src/paths.rs:15-40]()`  

Key functions:

| Function          | Return type | Description                                                        |
|-------------------|------------|--------------------------------------------------------------------|
| `project_dirs()`  | `Result<ProjectDirs>` | Returns XDG project dirs for `rice`.                            |
| `config_dir()`    | `Result<PathBuf>`     | `~/.config/rice`.                                               |
| `cache_dir()`     | `Result<PathBuf>`     | `~/.cache/rice`.                                                |
| `config_file()`   | `Result<PathBuf>`     | `~/.config/rice/config.toml`.                                   |
| `state_file()`    | `Result<PathBuf>`     | `~/.cache/rice/state.json`.                                     |
| `ensure_dir(p)`   | `Result<()>`          | `mkdir -p` for a directory path.                                |
| `expand_tilde(p)` | `PathBuf`             | Expands leading `~` or `~/...` using `$HOME`, otherwise returns unchanged. |

Sources: [src/paths.rs:15-60]()  

### Tilde expansion

`expand_tilde` converts `~` and `~/...` into absolute paths using `env::home_dir()`. It is used both on config fields and on paths passed to theme commands. `Sources: [src/paths.rs:42-60](), [src/config.rs:48-55](), [src/theme.rs:20-30]()`  

```mermaid
graph TD
  In["input Path"]
  ToStr["to_string_lossy()"]
  CheckRoot["raw == \"~\"?"]
  CheckPrefix["starts with \"~/\"?"]
  Home["home_dir() or ~"]
  Append["append rest"]
  Out["PathBuf result"]

  In --> ToStr
  ToStr --> CheckRoot
  CheckRoot --> Home
  Home --> Out

  CheckRoot --> CheckPrefix
  CheckPrefix --> Home
  CheckPrefix --> Out
  Home --> Append
  Append --> Out
```

This diagram depicts the conditional handling inside `expand_tilde`. `Sources: [src/paths.rs:42-60]()`  

---

## Configuration: `Config` Structure and Loading

### `Config` data model

The `Config` structure holds all persistent configuration, including wallpaper handling, backend selection, sorting behavior, extensions, theming, bar behavior, session startup commands, and notification preferences. `Sources: [src/config.rs:8-26](), [src/theme.rs:6-24](), [src/bar.rs:6-22](), [src/session.rs:6-18](), [src/notifications.rs:6-20]()`  

```mermaid
graph TD
  Config["Config"]
  WDir["wallpaper_dir: PathBuf"]
  Backend["backend: String"]
  Sort["sort: String"]
  Ext["extensions: Vec<String>"]
  Theme["theme: Theme"]
  Bar["bar: Bar"]
  Session["session: Session"]
  Notify["notifications: Notifications"]

  Config --> WDir
  Config --> Backend
  Config --> Sort
  Config --> Ext
  Config --> Theme
  Config --> Bar
  Config --> Session
  Config --> Notify
```

This class-style diagram captures the fields of `Config`. `Sources: [src/config.rs:8-26]()`  

Configuration-related component defaults come from their respective `Default` implementations:

| Component      | Key fields (subset)             | Default values                                                                 |
|----------------|---------------------------------|---------------------------------------------------------------------------------|
| `Theme`        | `enable`, `command`, `args`     | `enable = true`, `command = "wallust"`, `args = None`.                         |
| `Bar`          | `restart_on_theme`, `command`   | `restart_on_theme = true`, `command = "waybar"`.                               |
| `Session`      | `exec`                          | `["waybar", "swaync", "discord"]`.                                             |
| `Notifications`| `on_success`, `on_error`        | `on_success = false`, `on_error = true`.                                       |

Sources: [src/theme.rs:6-24](), [src/bar.rs:6-22](), [src/session.rs:6-18](), [src/notifications.rs:6-20]()  

Note that `Config` itself does not define `Default`; defaults are provided by the embedded types and by a TOML template file included as `DEFAULT`. `Sources: [src/config.rs:3-7](), [src/config.rs:28-31]()`  

### Config file location and auto-creation

`Config::load` is responsible for locating, initializing, and parsing the TOML configuration file. `Sources: [src/config.rs:28-56]()`  

```mermaid
graph TD
  Start["Config::load()"]
  Path["paths::config_file()"]
  Exists["config exists?"]
  Parent["path.parent()"]
  Mkdir["paths::ensure_dir(parent)"]
  WriteDef["write DEFAULT to file"]
  Read["read_to_string(path)"]
  Parse["toml::from_str"]
  Expand["expand_tilde(wallpaper_dir)"]
  Done["return Config"]

  Start --> Path
  Path --> Exists
  Exists --> Read
  Exists --> Parent
  Parent --> Mkdir
  Mkdir --> WriteDef
  WriteDef --> Read
  Read --> Parse
  Parse --> Expand
  Expand --> Done
```

This flow shows that if `config.toml` does not exist, it is auto-created from the built-in `DEFAULT` TOML string, directories are ensured, and then the config is read and parsed. `Sources: [src/config.rs:28-56](), [src/paths.rs:25-37]()`  

Key aspects:

- Uses `paths::config_file()` to derive the config path in `~/.config/rice/config.toml`.  
- If the file is missing:
  - Obtains the parent directory and ensures it exists via `paths::ensure_dir`.  
  - Writes the `DEFAULT` TOML string to the file.  
- Reads and parses TOML into `Config`.  
- Expands `wallpaper_dir` using `expand_tilde` so downstream code can rely on an absolute or untilded path.  

Sources: [src/config.rs:28-56](), [src/paths.rs:25-37]()  

### Image extension validation helper

The method `Config::is_valid_img` encapsulates extension validation: it checks whether a given file extension is included in `Config.extensions`. `Sources: [src/config.rs:58-62]()`  

```rust
pub fn is_valid_img(&self, img_ext: &str) -> bool {
    self.extensions.contains(&img_ext.to_string())
}
```

This is used when enumerating wallpapers to filter by allowed image types. `Sources: [src/config.rs:58-62](), [src/wall/mod.rs:86-97]()`  

---

## Runtime State: `State` Structure, Loading, and Saving

### `State` data model

`State` captures the mutable runtime information that must persist across CLI invocations: the currently selected wallpaper path and the active wallpaper backend. `Sources: [src/state.rs:7-20]()`  

```mermaid
graph TD
  State["State"]
  Wall["wallpaper: Option<PathBuf>"]
  Backend["backend: Option<String>"]

  State --> Wall
  State --> Backend
```

`Default` for `State` initializes both fields to `None`, meaning “no previous wallpaper/backend known”. `Sources: [src/state.rs:12-20]()`  

### State file location and lazy creation

The state is stored in `~/.cache/rice/state.json` as a pretty-printed JSON file. `Sources: [src/state.rs:22-56](), [src/paths.rs:31-37]()`  

```mermaid
graph TD
  Load["State::load()"]
  Path["paths::state_file()"]
  Exists["state file exists?"]
  Default["State::default()"]
  Read["read_to_string(path)"]
  Deserialize["serde_json::from_str"]
  Return["return State"]

  Load --> Path
  Path --> Exists
  Exists --> Read
  Exists --> Default
  Default --> Return
  Read --> Deserialize
  Deserialize --> Return
```

`State::load` only creates an in-memory default; it does not write a file if missing. The JSON file is only written during `State::save`. `Sources: [src/state.rs:22-43]()`  

Saving state:

```mermaid
graph TD
  Save["State::save()"]
  Path["paths::state_file()"]
  Parent["path.parent()"]
  Mkdir["paths::ensure_dir(parent)"]
  Serialize["serde_json::to_string_pretty(self)"]
  Write["write(path, json)"]
  Done["Ok(())"]

  Save --> Path
  Path --> Parent
  Parent --> Mkdir
  Mkdir --> Serialize
  Serialize --> Write
  Write --> Done
```

This ensures the cache directory exists before writing, and uses pretty JSON for readability. `Sources: [src/state.rs:45-56](), [src/paths.rs:31-37]()`  

---

## Interaction: How Commands Use Config and State

### CLI entry and command routing

The `main` entry point parses CLI arguments and delegates to submodules for `wall`, `bar`, and `session`. Only the `bar` command explicitly loads `Config` in `main`; other commands load `Config`/`State` internally. `Sources: [src/main.rs:1-24](), [src/cli.rs:1-33]()`  

```mermaid
graph TD
  Start["main()"]
  Parse["Cli::parse()"]
  CmdMatch["match command"]
  Wall["wall::*"]
  Bar["bar::restart"]
  Session["session::start"]
  LoadCfg["Config::load()"]

  Start --> Parse
  Parse --> CmdMatch
  CmdMatch --> Wall
  CmdMatch --> Bar
  CmdMatch --> Session
  Bar --> LoadCfg
```

This mapping shows that configuration/state logic is encapsulated in the feature modules rather than in `main`. `Sources: [src/main.rs:11-24]()`  

---

## Wallpaper Management and Sorting with Config and State

### Image listing using `Config`

The `wall` module’s `list_images` uses `Config` to read the wallpaper directory, filter by extensions, and optionally sort the resulting list. `Sources: [src/wall/mod.rs:82-106]()`  

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file()
                && path.extension().map_or(false, |ext| {
                    cfg.is_valid_img(&ext.to_string_lossy().to_lowercase())
                })
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }

    Ok(images)
}
```

- Uses `cfg.wallpaper_dir` as the directory root.  
- Filters by file extension using `cfg.is_valid_img`, which in turn checks `cfg.extensions`.  
- Fails early if no wallpapers are found.  
- Applies name-based sorting if `cfg.sort == "name"`.  

Sources: [src/wall/mod.rs:82-106](), [src/config.rs:58-62]()  

Configuration fields used here:

| Field            | Type                | Role in wallpaper logic                                     |
|------------------|---------------------|-------------------------------------------------------------|
| `wallpaper_dir`  | `PathBuf`           | Directory scanned for images.                              |
| `extensions`     | `Vec<String>`       | Allowed image file extensions.                             |
| `sort`           | `String`            | Controls ordering; `"name"` triggers sort by filename.     |

Sources: [src/config.rs:8-26](), [src/wall/mod.rs:82-106]()  

### Navigation (`next`, `prev`) and state updates

The shared `step` function implements both `next` and `prev` wallpaper navigation based on `State` and `Config`. `Sources: [src/wall/mod.rs:108-143]()`  

```mermaid
graph TD
  Step["step(delta)"]
  LoadCfg["Config::load()"]
  LoadState["State::load()"]
  List["list_images(cfg)"]
  Len["n = images.len()"]
  FindIdx["find current index"]
  Compute["next = (idx + delta) % n"]
  Backend["backend from state or cfg"]
  Set["backend::set()"]
  Theme["theme::apply()"]
  UpdState["update state fields"]
  Save["state.save()"]

  Step --> LoadCfg
  Step --> LoadState
  Step --> List
  List --> Len
  Len --> FindIdx
  FindIdx --> Compute
  Compute --> Backend
  Backend --> Set
  Set --> Theme
  Theme --> UpdState
  UpdState --> Save
```

Detailed behavior:  

- Loads `Config` and `State`.  
- Uses `list_images` to get candidates.  
- Determines current index based on `state.wallpaper` path, defaulting to `0` if unknown.  
- Computes next index via `rem_euclid` over image count.  
- Determines backend from `state.backend` or `cfg.backend` if state is empty.  
- Applies backend via `backend::set`.  
- Applies theme via `theme::apply`.  
- Updates `state.wallpaper` and `state.backend`, then persists via `state.save`.  

Sources: [src/wall/mod.rs:108-143](), [src/wall/backend.rs:1-21](), [src/theme.rs:26-39](), [src/state.rs:45-56](), [src/config.rs:8-26]()  

`next` and `prev` are simple wrappers:

```rust
pub fn next() -> Result<()> {
    step(1) 
}

pub fn prev() -> Result<()> {
    step(-1) 
}
```

Sources: [src/wall/mod.rs:145-151]()  

### Startup behavior with `wall::start`

`wall::start` re-applies the last used wallpaper and backend on session start. It is used both directly via CLI and indirectly in `session::start`. `Sources: [src/wall/mod.rs:153-187](), [src/session.rs:20-27]()`  

```mermaid
graph TD
  Start["wall::start()"]
  LoadCfg["Config::load()"]
  LoadState["State::load()"]
  List["list_images(cfg)"]
  Find["match state.wallpaper in images"]
  DefaultImg["fallback to images[0]"]
  ChooseImg["selected path"]
  ChooseBackend["backend from state or cfg"]
  Set["backend::set()"]
  Theme["theme::apply()"]
  Update["update state & backend"]
  Save["state.save()"]

  Start --> LoadCfg
  Start --> LoadState
  Start --> List
  List --> Find
  Find --> ChooseImg
  List --> DefaultImg
  DefaultImg --> ChooseImg
  ChooseImg --> ChooseBackend
  ChooseBackend --> Set
  Set --> Theme
  Theme --> Update
  Update --> Save
```

- If `state.wallpaper` is found in the current image list, it is reused; otherwise the first image is used.  
- If `state.backend` is missing, `cfg.backend` is used.  
- Same backend + theme application and state saving pattern as `step`.  

Sources: [src/wall/mod.rs:153-187](), [src/config.rs:8-26](), [src/state.rs:7-20](), [src/wall/backend.rs:1-21](), [src/theme.rs:26-39]()  

---

## Wallpaper Backend Integration

### Backend selection and `State.backend`

The `backend` submodule encapsulates how wallpapers are set using various tools and uses a string backend identifier that coordinates with configuration/state. `Sources: [src/wall/backend.rs:1-21](), [src/wall/mod.rs:108-143]()`  

```mermaid
graph TD
  Step["wall::step/start"]
  GetB["choose backend (state or config)"]
  Set["backend::set(path, backend)"]
  Cmd["cmd::run()"]

  Step --> GetB
  GetB --> Set
  Set --> Cmd
```

`backend::set` inspects the backend string and dispatches to external commands via `cmd::run`:

- `"hyprpaper"` → `hyprctl hyprpaper wallpaper eDP-1, <img_path>`.  
- `"swww"` → `swww img <img_path>`.  
- `"none"` → no-op `Ok(())`.  
- Any other string → error (`bail!("unkown backend {backend}")`).  

Sources: [src/wall/backend.rs:1-21](), [src/cmd.rs:1-16]()  

These backend identifiers are persisted in `State.backend`, chosen from `cfg.backend` when not yet set. `Sources: [src/wall/mod.rs:120-143](), [src/wall/mod.rs:170-187](), [src/state.rs:7-20](), [src/config.rs:8-26]()`  

---

## Theme Application and Bar Restart

### Theme configuration and defaults

The `Theme` struct defines theming behavior:

- `enable: bool` – toggles theme application.  
- `command: String` – theme tool to execute (default `"wallust"`).  
- `args: Option<Vec<String>>` – extra arguments appended to the command.  

Default: enabled, `wallust`, no extra args. `Sources: [src/theme.rs:6-24]()`  

### Theme application flow

`theme::apply` is invoked from wallpaper operations. It uses `Config` and `paths::expand_tilde` to build a `wallust`-style command and may trigger a bar restart. `Sources: [src/theme.rs:26-42](), [src/wall/mod.rs:108-143](), [src/wall/mod.rs:170-187](), [src/bar.rs:24-32]()`  

```mermaid
graph TD
  Apply["theme::apply()"]
  Check["if !cfg.theme.enable"]
  Expand["paths::expand_tilde(path)"]
  ToStr["Path::to_str()"]
  BuildArgs["build args [\"run\", img, ...]"]
  Run["cmd::run(theme.command, args)"]
  RestartCheck["if cfg.bar.restart_on_theme"]
  BarRestart["bar::restart(cfg)"]

  Apply --> Check
  Check --> Expand
  Check --> Apply
  Expand --> ToStr
  ToStr --> BuildArgs
  BuildArgs --> Run
  Run --> RestartCheck
  RestartCheck --> BarRestart
  RestartCheck --> Apply
```

Key points:

- If `cfg.theme.enable` is false, theming is skipped.  
- The wallpaper path is first tilde-expanded, then converted to a UTF-8 string.  
- Base args are `["run", "<img_path>"]`, with `cfg.theme.args` appended if present.  
- `cmd::run` executes the theme command.  
- If `cfg.bar.restart_on_theme` is true, `bar::restart` is called to refresh the bar.  

Sources: [src/theme.rs:26-42](), [src/paths.rs:42-60](), [src/bar.rs:24-32](), [src/cmd.rs:1-16]()  

### Bar restart behavior and configuration

`Bar` contains:

- `restart_on_theme: bool` – whether theme application triggers a bar restart.  
- `command: String` – bar binary name, default `"waybar"`.  

`bar::restart` uses `cmd::run("pkill", &[&cfg.bar.command])` to terminate existing bar instances, then spawns a new one. `Sources: [src/bar.rs:6-22](), [src/bar.rs:24-32]()`  

```mermaid
graph TD
  ThemeApply["theme::apply()"]
  Check["bar.restart_on_theme?"]
  Restart["bar::restart(cfg)"]
  Kill["cmd::run(\"pkill\", [bar.command])"]
  Spawn["Command::new(bar.command).spawn()"]

  ThemeApply --> Check
  Check --> Restart
  Restart --> Kill
  Restart --> Spawn
```

This connects configuration flags to process-level behavior, integrating theme and bar management. `Sources: [src/theme.rs:36-42](), [src/bar.rs:24-32](), [src/cmd.rs:1-16]()`  

---

## Session Startup and Config

### Session configuration and startup flow

`Session` configuration determines which executables are launched on `rice session start`. `Sources: [src/session.rs:6-18](), [src/session.rs:20-27]()`  

- `Session.exec: Vec<String>` – list of commands to spawn. Default is `["waybar", "swaync", "discord"]`.  

`session::start`:

1. Loads `Config`.  
2. Iterates over `cfg.session.exec`.  
3. For each, spawns a process with `Command::new(&exec).spawn()`.  
4. After launching all, calls `crate::wall::start()` to re-apply wallpaper, backend, and theme.  

```mermaid
graph TD
  SessStart["session::start()"]
  LoadCfg["Config::load()"]
  LoopExec["for exec in cfg.session.exec"]
  Spawn["Command::new(exec).spawn()"]
  WallStart["wall::start()"]

  SessStart --> LoadCfg
  LoadCfg --> LoopExec
  LoopExec --> Spawn
  LoopExec --> WallStart
```

This session logic ties configuration (`Session`) together with the previously described wallpaper and theme/state behavior. `Sources: [src/session.rs:20-27](), [src/config.rs:8-26](), [src/wall/mod.rs:153-187]()`  

---

## Notifications and Their Configuration

### Notifications structure and defaults

`Notifications` defines preferences for success and error notifications:

- `on_success: bool` – default `false`.  
- `on_error: bool` – default `true`.  

`Sources: [src/notifications.rs:6-20](), [src/config.rs:8-26]()`  

```mermaid
graph TD
  Notif["Notifications"]
  Succ["on_success: bool"]
  Err["on_error: bool"]

  Notif --> Succ
  Notif --> Err
```

Currently, the boolean settings are part of `Config` (via `Config.notifications`) but are not yet used to gate notification emission; `notification_success` and `notification_error` are unconditional helpers. `Sources: [src/config.rs:8-26](), [src/notifications.rs:22-43](), [src/wall/mod.rs:136-140](), [src/wall/mod.rs:181-185]()`  

### Notification helpers in use

`notification_success` is called after successful wallpaper changes and `wall::start`. `Sources: [src/wall/mod.rs:136-140](), [src/wall/mod.rs:181-185](), [src/notifications.rs:22-34]()`  

```mermaid
graph TD
  Step["wall::step/start"]
  Success["notification_success()"]
  Library["notify_rust::Notification"]

  Step --> Success
  Success --> Library
```

`notification_error` is defined but not yet used in the provided code. Both helpers construct `notify_rust::Notification` with specific app name, icons, categories, and urgency. `Sources: [src/notifications.rs:22-43]()`  

---

## Command Execution Helper and Error Handling

Although not configuration/state per se, the `cmd` module is used by multiple components that rely on config to determine which external commands to invoke. `Sources: [src/cmd.rs:1-16](), [src/theme.rs:26-39](), [src/bar.rs:24-32](), [src/wall/backend.rs:1-21]()`  

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Modules like `theme`, `bar`, and `wall::backend` pass in command names and arguments derived from `Config` and `State`, centralizing process execution and error reporting. `Sources: [src/cmd.rs:1-16](), [src/theme.rs:26-39](), [src/bar.rs:24-32](), [src/wall/backend.rs:1-21]()`  

---

## Summary

Configuration and state management in `rice` hinge on two core data structures: `Config`, representing persistent user preferences stored as TOML under `~/.config/rice/config.toml`, and `State`, representing mutable runtime information stored as JSON under `~/.cache/rice/state.json`. The `paths` module abstracts the filesystem layout and tilde expansion, while feature modules (`wall`, `theme`, `bar`, `session`, and `notifications`) consume `Config` and `State` to coordinate wallpaper selection, backend invocation, theming, bar restarts, and session startup. `Sources: [src/config.rs:1-62](), [src/state.rs:1-56](), [src/paths.rs:15-60](), [src/wall/mod.rs:82-187](), [src/theme.rs:6-42](), [src/bar.rs:6-32](), [src/session.rs:6-27](), [src/notifications.rs:6-43]()`  

This design keeps configuration parsing, state persistence, and path resolution well-contained while exposing simple high-level operations to the CLI entry point and, by extension, to Hyprland keybindings.

---

<a id="page-extending-rice"></a>

## Extensibility and Customization

**Related Files**:
- `src/config.rs`
- `examples/config.toml`
- `src/wall/backend.rs`
- `src/theme.rs`
- `src/bar.rs`
- `src/session.rs`

**Related Pages**:
- [Module Map and Component Relationships](#page-module-map)
- [Configuration and State Management](#page-config-and-state)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [examples/config.toml](https://github.com/Cody-will/rice/blob/master/examples/config.toml)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
</details>

# Extensibility and Customization

The `rice` project is a small Rust CLI that orchestrates Hyprland desktop components such as wallpapers, theme generation (`wallust`), status bar (`waybar`), and session startup commands. Extensibility and customization are primarily driven by a TOML configuration file, modular feature structs (`Theme`, `Bar`, `Session`, `Notifications`), and a simple command abstraction for invoking external binaries.  
Sources: [README.md:1-41](), [src/main.rs:1-21](), [src/cli.rs:1-39]()

This page documents how the system can be extended and customized via configuration, component defaults, pluggable commands, and filesystem conventions. It focuses on the configuration model, command execution, wallpaper backends, theming, bar management, and session startup pipeline.  
Sources: [src/config.rs:1-38](), [examples/config.toml](), [src/theme.rs:1-36](), [src/bar.rs:1-22](), [src/session.rs:1-22]()

---

## Overview of the Extensibility Model

At a high level, extensibility is achieved through:

- A typed `Config` struct that maps to `config.toml`, with nested feature structs (`Theme`, `Bar`, `Session`, `Notifications`), many of which have `Default` implementations to auto-fill missing keys.  
- A `cmd::run` helper that executes external binaries with arguments, allowing different wallpaper backends, theme generators, and bar commands.  
- A `Theme::apply` flow that can pass arbitrary arguments to the theme command.  
- A `Session` configuration that lists arbitrary executables to launch at session start.  

Sources: [src/config.rs:1-36](), [examples/config.toml](), [src/cmd.rs:1-18](), [src/theme.rs:1-35](), [src/session.rs:1-22]()

```mermaid
graph TD
  A["User config.toml"]
  B["Config::load"]
  C["Theme / Bar / Session / Notifications"]
  D["cmd::run"]
  E["External tools"]

  A --> B
  B --> C
  C --> D
  D --> E
```

This diagram shows how user configuration flows into typed components, which then invoke external tools via `cmd::run`.  
Sources: [src/config.rs:1-36](), [src/theme.rs:24-35](), [src/bar.rs:16-22](), [src/session.rs:14-22](), [src/cmd.rs:1-18]()

---

## Configuration File and `Config` Struct

Sources: [src/config.rs:1-41](), [examples/config.toml]()

### Config Location and Auto-Creation

- Config path: `~/.config/rice/config.toml`, derived using `paths::config_file()`.  
- If the file does not exist, `Config::load` writes a default config from `examples/config.toml` (embedded via `include_str!`).  
- The parent directory is created via `paths::ensure_dir`.  

Sources: [src/paths.rs:22-37](), [src/config.rs:16-30](), [examples/config.toml]()

```mermaid
graph TD
  A["Config::load"]
  B["paths::config_file"]
  C["Check exists"]
  D["Write DEFAULT"]
  E["Read to string"]
  F["toml::from_str"]
  G["Expand tilde"]

  A --> B
  B --> C
  C --> D
  C --> E
  D --> E
  E --> F
  F --> G
```

This flow shows how configuration is located, created if missing, parsed, and normalized.  
Sources: [src/config.rs:16-36](), [src/paths.rs:22-37]()

### Config Schema

The `Config` struct defines the primary customization surface:  
Sources: [src/config.rs:10-23]()

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Corresponding example TOML:  
Sources: [examples/config.toml]()

```toml
wallpaper_dir = "~/Pictures/walls"
backend = "swww"          # swww | hyprpaper | mpvpaper | none
sort = "name"             # name | mtime | random
extensions = ["jpg", "jpeg", "png", "webp"]

[theme]
enable = true
command = "wallust"
args = []

[bar]
restart_on_theme = true
command = "waybar"

[session]
exec = [
  "waybar",
  "swaync",
]
```

### Config Fields and Customization Options

| Field                     | Type              | Description                                                      | Default behavior                            |
|---------------------------|-------------------|------------------------------------------------------------------|---------------------------------------------|
| `wallpaper_dir`          | `PathBuf`         | Directory to scan for wallpapers.                               | Taken from TOML; `~` expanded at load.     |
| `backend`                | `String`          | Name of wallpaper backend (e.g. `"swww"`, `"hyprpaper"`, `"none"`). | Used as default backend in wall logic.     |
| `sort`                   | `String`          | Sorting strategy for wallpapers (e.g. `"name"`).                 | Only `"name"` explicitly handled in code.  |
| `extensions`             | `Vec<String>`     | Allowed image file extensions.                                   | Used by `Config::is_valid_img`.            |
| `theme`                  | `Theme`           | Theming behavior (enable flag, command, extra args).            | Has `Default` implementation.              |
| `bar`                    | `Bar`             | Bar restart behavior and command name.                           | Has `Default` implementation.              |
| `session`                | `Session`         | List of executables to run at session start.                     | Has `Default` implementation.              |
| `notifications`          | `Notifications`   | Flags for success and error notifications.                       | Has `Default` implementation.              |

Sources: [src/config.rs:10-23](), [src/theme.rs:7-19](), [src/bar.rs:7-19](), [src/session.rs:7-17](), [src/notifications.rs:5-17]()

The method `Config::is_valid_img(&self, img_ext: &str) -> bool` centralizes extension filtering for wallpaper discovery.  
Sources: [src/config.rs:38-42]()

---

## Filesystem and Path Customization

Sources: [src/paths.rs:1-55](), [src/config.rs:32-36]()

### XDG-Based Directories

`paths.rs` defines project-specific directories using `directories::ProjectDirs`:

- Config directory: `paths::config_dir()` → `~/.config/rice` on Linux.  
- Cache directory: `paths::cache_dir()` → `~/.cache/rice`.  
- Config file: `paths::config_file()` → `~/.config/rice/config.toml`.  
- State file: `paths::state_file()` → `~/.cache/rice/state.json`.  

Sources: [src/paths.rs:15-37](), [src/state.rs:15-37]()

### Tilde Expansion

`paths::expand_tilde` supports `~` and `~/...` patterns, used for `Config.wallpaper_dir` and theming paths:

- `"~"` becomes `$HOME`.  
- `"~/subdir"` becomes `$HOME/subdir`.  
- Other paths remain unchanged.  

Sources: [src/paths.rs:39-55](), [src/config.rs:32-36](), [src/theme.rs:21-23]()

```mermaid
graph TD
  A["Path input"]
  B["Check equal ~"]
  C["Check prefix ~/"]
  D["Use home_dir"]
  E["Return unchanged"]

  A --> B
  B --> D
  B --> C
  C --> D
  C --> E
```

This diagram summarizes the tilde expansion logic.  
Sources: [src/paths.rs:39-55]()

---

## Theme System Extensibility

Sources: [src/theme.rs:1-35](), [examples/config.toml](), [src/bar.rs:7-22]()

### `Theme` Struct and Defaults

The `Theme` struct is nested under `Config` and controls theming behavior:  

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Theme {
    enable: bool,
    command: String,
    args: Option<Vec<String>>
}
```

`Default` values:

- `enable: true`  
- `command: "wallust"`  
- `args: None`  

Sources: [src/theme.rs:7-19]()

This means that if `[theme]` is omitted or partially specified in `config.toml`, missing values fall back to these defaults.  
Sources: [src/theme.rs:7-19](), [src/config.rs:10-23]()

### Applying a Theme

`theme::apply` is the central hook to run a theme command after setting a wallpaper:

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Sources: [src/theme.rs:21-35]()

Key extensibility points:

- `cfg.theme.command` controls which binary is executed (default `"wallust"`).  
- `cfg.theme.args` allows passing additional arbitrary string arguments to the theme command.  
- The theme command is always invoked with `"run"` and the wallpaper path as the first two arguments, followed by extra args from config.  
- Bar restart behavior is controlled via `cfg.bar.restart_on_theme`.  

Sources: [src/theme.rs:21-35](), [src/bar.rs:7-22](), [examples/config.toml]()

```mermaid
graph TD
  A["theme::apply"]
  B["Check enable"]
  C["Expand tilde"]
  D["Build args"]
  E["cmd::run theme"]
  F["Check bar flag"]
  G["bar::restart"]

  A --> B
  B --> C
  C --> D
  D --> E
  E --> F
  F --> G
```

This diagram shows the ordering of steps when applying a theme, including an optional bar restart.  
Sources: [src/theme.rs:21-35](), [src/bar.rs:16-22]()

### Configurable Theme Snippet

Example customizing the theme command and extra args:

```toml
[theme]
enable = true
command = "wallust"
args = ["--backend", "colorthief"]
```

This results in the executed command being equivalent to:  
`wallust run <wallpaper_path> --backend colorthief`  
Sources: [src/theme.rs:21-31](), [examples/config.toml]()

---

## Bar Integration and Customization

Sources: [src/bar.rs:1-22](), [src/theme.rs:31-35](), [examples/config.toml]()

### `Bar` Struct and Defaults

The `Bar` configuration controls how the status bar process is managed:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}
```

Default values:

- `restart_on_theme: true`  
- `command: "waybar"`  

Sources: [src/bar.rs:7-19]()

This is customizable via the `[bar]` section in `config.toml`.  
Sources: [examples/config.toml]()

### Restarting the Bar

`bar::restart` uses the configured command:

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:16-22]()

Behavior:

- First calls `pkill <bar.command>` via `cmd::run`, expecting the bar to be killed.  
- Then starts a new process using `std::process::Command::new(&cfg.bar.command).spawn()`.  
- This function is automatically invoked from `theme::apply` when `restart_on_theme` is true.  

Sources: [src/bar.rs:16-22](), [src/theme.rs:31-35]()

```mermaid
graph TD
  A["theme::apply"]
  B["restart_on_theme?"]
  C["bar::restart"]
  D["cmd::run pkill"]
  E["spawn bar"]

  A --> B
  B --> C
  C --> D
  C --> E
```

This diagram shows how bar restart is integrated into the theming pipeline.  
Sources: [src/theme.rs:31-35](), [src/bar.rs:16-22]()

### Custom Bar Example

```toml
[bar]
restart_on_theme = false
command = "waybar"
```

In this configuration, the same bar command is used, but it will not be automatically restarted after applying a theme.  
Sources: [examples/config.toml](), [src/bar.rs:7-19](), [src/theme.rs:31-35]()

---

## Session Startup Customization

Sources: [src/session.rs:1-22](), [examples/config.toml](), [src/main.rs:12-19]()

### `Session` Struct and Defaults

`Session` models the list of startup commands:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}

impl Default for Session {
    fn default() -> Self {
        Self {
            exec: vec!["waybar".into(), "swaync".into(), "discord".into()],
        }
    }
}
```

Sources: [src/session.rs:3-17]()

This can be overridden in `[session]` in `config.toml`, which provides a list of binary names to execute.  
Sources: [examples/config.toml]()

### Session Start Flow

`session::start` runs configured commands and then starts the wallpaper / theme pipeline:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:19-22](), [src/wall/mod.rs:48-76]()

Key points:

- Executes each `exec` entry as a new process via `std::process::Command::new(&exec).spawn()`.  
- Uses `Config::load()` to pick up overrides from `config.toml`.  
- After all session commands are spawned, calls `wall::start()` to set wallpaper and apply theme/backend according to state and config.  

Sources: [src/session.rs:19-22](), [src/config.rs:16-36](), [src/wall/mod.rs:48-76]()

```mermaid
graph TD
  A["session::start"]
  B["Config::load"]
  C["Loop exec list"]
  D["spawn processes"]
  E["wall::start"]

  A --> B
  A --> C
  C --> D
  A --> E
```

This diagram illustrates the sequence of operations when starting a session.  
Sources: [src/session.rs:19-22](), [src/wall/mod.rs:48-76]()

---

## Wallpaper Backends and Image Selection

Sources: [src/wall/backend.rs:1-24](), [src/wall/mod.rs:1-76](), [src/config.rs:10-23](), [examples/config.toml]()

### Backend Selection and Toggle

`Config.backend` holds the default backend name as a string.  
Sources: [src/config.rs:10-16](), [examples/config.toml]()

`wall/backend.rs` maps backend names to concrete commands:

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:5-17]()

The `toggle` function is currently a stub:

```rust
pub fn toggle(state: &State, cfg: &Config) -> Result<()> {
    Ok(())
}
```

Sources: [src/wall/backend.rs:19-22]()

### Image Listing and Sorting

`list_images` collects wallpaper candidates from `cfg.wallpaper_dir`:

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
     Ok(images)
}
```

Sources: [src/wall/mod.rs:61-84](), [src/config.rs:38-42]()

Key extensibility points:

- `Config.extensions` controls which file extensions are accepted, via `Config::is_valid_img`.  
- `Config.sort` currently influences name-based sorting (`"name"`). Other sort values are stored but not explicitly acted upon in the code.  

Sources: [examples/config.toml](), [src/config.rs:10-23](), [src/wall/mod.rs:77-84]()

### Wallpaper Navigation and Start

`wall::next`, `wall::prev`, and `wall::start` are the primary entry points:

```rust
pub fn next() -> Result<()> {
    step(1) 
}

pub fn prev() -> Result<()> {
    step(-1) 
}
```

Sources: [src/wall/mod.rs:86-93]()

`step` chooses the next image, applies backend and theme, updates state, and emits a notification:

```rust
fn step(delta: isize) -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;
    let n = images.len() as isize;

    let idx = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().position(|p| p == cur))
        .unwrap_or(0) as isize;

    let next = (idx + delta).rem_euclid(n) as usize;
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str());

    backend::set(&images[next], backend)?;
    theme::apply(&images[next], &cfg)?;
    state.wallpaper = Some(images[next].clone());
    state.backend = Some(backend.to_string());
    state.save()?;
    notification_success("Success", "Wallpaper and colors saved and set");
    println!("{}", images[next].display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:86-110](), [src/state.rs:15-45](), [src/notifications.rs:21-33]()

`wall::start` uses stored state (if any) to pick the initial wallpaper and backend, falling back to config defaults:  

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:48-76]()

```mermaid
graph TD
  A["wall::step"]
  B["Config::load"]
  C["State::load"]
  D["list_images"]
  E["Compute index"]
  F["backend::set"]
  G["theme::apply"]
  H["Update state"]
  I["notification_success"]

  A --> B
  A --> C
  A --> D
  A --> E
  A --> F
  A --> G
  A --> H
  A --> I
```

This diagram captures the wallpaper stepping pipeline and where configuration and state are used.  
Sources: [src/wall/mod.rs:86-110](), [src/state.rs:15-45](), [src/notifications.rs:21-33]()

---

## Command Execution Abstraction

Sources: [src/cmd.rs:1-18](), [src/theme.rs:21-35](), [src/bar.rs:16-22](), [src/wall/backend.rs:5-17]()

`cmd::run` is the reusable abstraction for executing external commands synchronously:

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:1-18]()

This function is used by:

- `theme::apply` to run the theme command.  
- `bar::restart` to call `pkill <bar.command>`.  
- `wall/backend::set` to execute wallpaper backends (`hyprctl`, `swww`).  

Sources: [src/theme.rs:29-33](), [src/bar.rs:16-18](), [src/wall/backend.rs:5-17]()

Extensibility is achieved by allowing config to control the command names (`cfg.theme.command`, `cfg.bar.command`, `cfg.backend`→mapped to concrete binaries).  

---

## State and Notifications Customization

Sources: [src/state.rs:1-45](), [src/notifications.rs:1-33](), [src/config.rs:10-23]()

### Persistent State

`State` persists the current wallpaper and backend:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:7-15]()

- Stored at `paths::state_file()` → `~/.cache/rice/state.json`.  
- `State::load` returns default state if file does not exist.  
- `State::save` writes pretty-printed JSON after ensuring the parent directory exists.  

Sources: [src/state.rs:17-45](), [src/paths.rs:29-37]()

This state is used by `wall::step` and `wall::start` to implement navigation and remember selections.  
Sources: [src/wall/mod.rs:48-76](), [src/wall/mod.rs:86-110]()

### Notifications Configuration

`Notifications` struct:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}

impl Default for Notifications {
    fn default() -> Self {
        Self {
            on_success: false,
            on_error: true,
        }
    }
}
```

Sources: [src/notifications.rs:5-17]()

Two helper functions display desktop notifications using `notify_rust`:

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}
```

```rust
pub fn notification_error(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("dialog-error")
        .hint(Hint::Category("transfer.error".to_string()))
        .urgency(Urgency::Critical)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:19-33]()

Note: While `Config` includes a `notifications: Notifications` field, the provided code does not currently consult `on_success` or `on_error` flags before calling these functions. Notifications are triggered directly from `wall` logic.  
Sources: [src/config.rs:10-23](), [src/wall/mod.rs:104-110]()

---

## CLI Entry Points and Extensible Commands

Sources: [src/main.rs:1-21](), [src/cli.rs:1-39]()

The CLI structure exposes extensible commands mapped to internal modules:

```rust
#[derive(Subcommand)]
pub enum Command {
    Wall {
        #[command(subcommand)]
        action: WallAction,
    },
    Bar {
        #[command(subcommand)]
        action: BarAction,
    },
    Session {
        #[command(subcommand)]
        action: SessionAction,
    },
}
```

Sources: [src/cli.rs:11-27]()

`main` dispatches subcommands:

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

Sources: [src/main.rs:9-21]()

Extensibility here involves adding new actions or subcommands and wiring them to appropriate modules, while still leveraging the configuration and `cmd::run` abstraction.  

```mermaid
graph TD
  A["CLI input"]
  B["Cli::parse"]
  C["Command::Wall"]
  D["Command::Bar"]
  E["Command::Session"]
  F["wall::*"]
  G["bar::restart"]
  H["session::start"]

  A --> B
  B --> C
  B --> D
  B --> E
  C --> F
  D --> G
  E --> H
```

This diagram shows how CLI commands map to extensible modules.  
Sources: [src/cli.rs:1-39](), [src/main.rs:9-21]()

---

## Summary

Extensibility and customization in `rice` revolve around a strongly typed configuration model, modular feature-specific structs with sensible defaults, and a thin abstraction over external command execution. Users can customize wallpaper directories, backends, theme commands and arguments, bar restart behavior and command, session startup processes, and notification preferences via `config.toml`. The wallpaper, theme, bar, and session modules coordinate these settings using shared `Config`, `State`, `paths`, and `cmd` utilities, enabling flexible integration of different desktop components without modifying the core Rust code.  
Sources: [src/config.rs:1-42](), [examples/config.toml](), [src/theme.rs:1-35](), [src/bar.rs:1-22](), [src/session.rs:1-22](), [src/wall/backend.rs:1-22](), [src/wall/mod.rs:48-110](), [src/state.rs:7-45](), [src/paths.rs:15-55](), [src/cmd.rs:1-18]()

---

<a id="page-build-and-install"></a>

## Build, Installation, and Development Workflow

**Related Files**:
- `README.md`
- `Cargo.toml`
- `Cargo.lock`
- `rustfmt.toml`
- `.gitignore`

**Related Pages**:
- [Project Overview](#page-intro)
- [Extensibility and Customization](#page-extending-rice)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/Cody-will/rice/blob/master/README.md)
- [Cargo.toml](https://github.com/Cody-will/rice/blob/master/Cargo.toml)
- [Cargo.lock](https://github.com/Cody-will/rice/blob/master/Cargo.lock)
- [rustfmt.toml](https://github.com/Cody-will/rice/blob/master/rustfmt.toml)
- [.gitignore](https://github.com/Cody-will/rice/blob/master/.gitignore)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
- [src/cli.rs](https://github.com/Cody-will/rice/blob/master/src/cli.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/error.rs](https://github.com/Cody-will/rice/blob/master/src/error.rs)
</details>

# Build, Installation, and Development Workflow

The `rice` project is a small Rust CLI tool used to orchestrate wallpapers, theming, the bar, and session startup on a Hyprland desktop. Its build and development workflow is centered around the standard Rust toolchain (`cargo`), with simple commands for building, installing, and iterating on changes. `rice` is designed to be installed as a binary on the user’s system and invoked from Hyprland keybinds and startup hooks.  
Sources: [README.md:1-9](), [README.md:45-69](), [src/main.rs:1-21]()

This page describes how to build and install the `rice` binary, how configuration and state files are created and managed at runtime, and how developers should work with the codebase during development (including formatting, linting, and release builds).  
Sources: [README.md:45-69](), [src/config.rs:1-35](), [src/paths.rs:1-66]()

---

## 1. Project Overview of Build Artifacts

The main build artifact of this project is the `rice` binary, installed into the user’s cargo bin directory (typically `~/.cargo/bin`). The README describes that Hyprland keybinds call this binary, which then orchestrates operations such as setting wallpapers, calling `wallust`, manipulating the bar via `waybar`, and starting session programs.  
Sources: [README.md:1-15](), [README.md:55-63](), [src/main.rs:1-21]()

The source tree layout relevant to the build is:

```text
src/
  main.rs      clap entry
  cli.rs       subcommands
  config.rs    config.toml
  state.rs     state.json
  wall/        next / prev / backend
  theme.rs     wallust
  bar.rs
  session.rs
```

Sources: [README.md:71-86]()

These modules are compiled together into the single `rice` executable via Cargo, using the crate metadata defined in `Cargo.toml`.  
Sources: [Cargo.toml](), [src/main.rs:1-21]()

### High-Level Build Artifact Flow

```mermaid
graph TD
  A["Source files"] --> B["cargo build"]
  B["cargo build"] --> C["rice binary"]
  C["rice binary"] --> D["~/.cargo/bin/rice"]
  D["~/.cargo/bin/rice"] --> E["Hyprland binds"]
```

This diagram illustrates how the Rust source files are compiled into the `rice` binary with Cargo and then used from Hyprland keybindings.  
Sources: [README.md:45-63](), [README.md:71-86](), [src/main.rs:1-21]()

---

## 2. Installation Workflow

### 2.1 Prerequisites and Tooling

The README specifies that `rice` requires a “recent Rust toolchain,” which can be obtained via `rustup` or the Arch `rust` package.  
Sources: [README.md:45-49]()

The project uses Cargo as its build system and package manager, driven by `Cargo.toml`. While the full contents of `Cargo.toml` are not detailed in the provided context, it is referenced as the manifest for building the project.  
Sources: [Cargo.toml]()

### 2.2 Building and Installing the Binary

The installation workflow is:

```bash
git clone git@github.com:Skubaaaaa/rice.git
cd rice
cargo install --path .
```

After installation, the `rice` binary is placed in `~/.cargo/bin`, and the README recommends ensuring this directory is on the `PATH`.  
Sources: [README.md:51-59]()

Rebuilding after changes (for example during development) uses the same `cargo install --path .` command to update the installed binary.  
Sources: [README.md:61-63]()

#### Installation Flow Diagram

```mermaid
graph TD
  A["Clone repo"] --> B["cd rice"]
  B["cd rice"] --> C["cargo install --path ."]
  C["cargo install --path ."] --> D["Build & install"]
  D["Build & install"] --> E["~/.cargo/bin/rice"]
  E["~/.cargo/bin/rice"] --> F["Use in Hyprland"]
```

This diagram shows the user’s installation steps leading to an installed `rice` binary used by Hyprland.  
Sources: [README.md:45-63]()

### 2.3 Hyprland Integration After Install

The README gives sample Lua configuration for Hyprland bindings, all of which invoke `rice` with subcommands:

```lua
local rice = "rice"

hl.bind(mainMod .. " + W",         hl.dsp.exec_cmd(rice .. " wall next"))
hl.bind(mainMod .. " + SHIFT + W", hl.dsp.exec_cmd(rice .. " wall prev"))
hl.bind(mainMod .. " + O",         hl.dsp.exec_cmd(rice .. " wall backend toggle"))
hl.bind(mainMod .. " + R",         hl.dsp.exec_cmd(rice .. " bar restart"))

hl.on("hyprland.start", function()
  hl.exec_cmd(rice .. " session start")
end)
```

Sources: [README.md:65-79]()

The available CLI subcommands are defined in `src/cli.rs` and wired in `src/main.rs`.  
Sources: [src/cli.rs:1-40](), [src/main.rs:8-21]()

---

## 3. Development Workflow

### 3.1 Standard Dev Commands

The README describes a minimal development workflow using three key Cargo commands:

```bash
cargo fmt
cargo clippy
cargo build --release
```

Sources: [README.md:88-94]()

- `cargo fmt`: Runs Rustfmt using the configuration in `rustfmt.toml`.  
  Sources: [rustfmt.toml](), [README.md:88-94]()
- `cargo clippy`: Runs the Clippy linter for static analysis.  
  Sources: [README.md:88-94]()
- `cargo build --release`: Builds an optimized release binary in the target directory.  
  Sources: [README.md:88-94]()

#### Development Command Flow

```mermaid
graph TD
  A["Edit code"] --> B["cargo fmt"]
  B["cargo fmt"] --> C["cargo clippy"]
  C["cargo clippy"] --> D["cargo build --release"]
  D["cargo build --release"] --> E["Release binary"]
```

This diagram represents the typical loop of editing, formatting, linting, and building during development.  
Sources: [README.md:88-94]()

### 3.2 Project Formatting and Ignore Rules

The repository includes `rustfmt.toml` (for formatting) and `.gitignore` (for version control ignores). While their exact contents are not shown, their presence implies:

- A consistent formatting style is enforced by running `cargo fmt`.  
  Sources: [rustfmt.toml](), [README.md:88-94]()
- Certain build artifacts or environment-specific files are excluded from version control using `.gitignore`.  
  Sources: [.gitignore]()

---

## 4. Runtime Configuration and State Management

Although not strictly part of `cargo`-based build steps, `rice` automatically manages configuration and state files at runtime. Understanding this is important for development and testing because new developers will see files created in their home directory during execution.

### 4.1 Configuration File Lifecycle

The configuration file lives at `~/.config/rice/config.toml`. The path is derived via XDG base directories using the `directories` crate and helper functions in `src/paths.rs`.  
Sources: [README.md:25-36](), [src/paths.rs:10-34](), [src/config.rs:1-13]()

Key functions:

- `paths::project_dirs()` returns `ProjectDirs` with the qualifier `rice`.  
  Sources: [src/paths.rs:10-18]()
- `paths::config_dir()` returns `~/.config/rice`.  
  Sources: [src/paths.rs:20-23]()
- `paths::config_file()` returns `~/.config/rice/config.toml`.  
  Sources: [src/paths.rs:29-32]()

`Config::load()` handles creating and loading the config:

```rust
pub fn load() -> Result<Config> {
    let path = paths::config_file()?;

    if !path.exists() {
        let parent = path.parent().context("Config path has no parent")?;
        paths::ensure_dir(parent)?;
        std::fs::write(&path, DEFAULT)
            .with_context(|| format!("failed to write {}", path.display()))?;
    }

    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let mut cfg: Config = toml::from_str::<Config>(&raw)
        .with_context(|| format!("failed to parse {}", path.display()))?;

    cfg.wallpaper_dir = paths::expand_tilde(&cfg.wallpaper_dir);

    Ok(cfg)
}
```

Sources: [src/config.rs:16-37]()

- If `config.toml` does not exist, it writes a default configuration from `examples/config.toml`.  
  Sources: [src/config.rs:1-7](), [src/config.rs:16-26]()
- It then reads and parses the file using `toml::from_str`.  
  Sources: [src/config.rs:28-31]()
- It expands `~` in `wallpaper_dir` using `paths::expand_tilde`.  
  Sources: [src/config.rs:33-35](), [src/paths.rs:44-66]()

#### Config Data Model

`Config` is a deserializable struct:

```rust
#[derive(Deserialize, Debug)]
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:9-15]()

Config-related helper:

```rust
pub fn is_valid_img(&self, img_ext: &str) -> bool {
    self.extensions.contains(&img_ext.to_string())
}
```

Sources: [src/config.rs:37-40]()

#### Config Fields Summary

| Field           | Type         | Description                                                  | Default Source / Behavior                         |
|----------------|-------------|--------------------------------------------------------------|---------------------------------------------------|
| `wallpaper_dir`| `PathBuf`   | Directory containing wallpapers; `~` is expanded.            | Default from `examples/config.toml` if missing.   |
| `backend`      | `String`    | Wallpaper backend (`swww`, `hyprpaper`, `none`, etc.).      | Default from `examples/config.toml`.              |
| `sort`         | `String`    | Sorting mode for wallpapers (`name`, etc.).                  | Default from `examples/config.toml`.              |
| `extensions`   | `Vec<String>`| Allowed image extensions.                                   | Default from `examples/config.toml`.              |
| `theme`        | `Theme`     | Theme integration settings (e.g., `wallust` command).        | Has its own `Default`.                           |
| `bar`          | `Bar`       | Bar restart command and flags.                               | Has its own `Default`.                           |
| `session`      | `Session`   | Programs to start with the session.                          | Has its own `Default`.                           |
| `notifications`| `Notifications` | Notification toggles.                                   | Has its own `Default`.                           |

Sources: [README.md:25-42](), [src/config.rs:9-15](), [src/theme.rs:6-22](), [src/bar.rs:5-18](), [src/session.rs:4-18](), [src/notifications.rs:3-18]()

### 4.2 State File Lifecycle

The state file lives at `~/.cache/rice/state.json`. Paths are resolved using `paths.rs`:

- `paths::cache_dir()` → `~/.cache/rice`.  
  Sources: [src/paths.rs:25-28]()
- `paths::state_file()` → `~/.cache/rice/state.json`.  
  Sources: [src/paths.rs:34-37]()

The runtime state is represented as:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:7-13]()

With default values:

```rust
impl Default for State {
    fn default() -> Self {
        Self {
            wallpaper: None,
            backend: None,
        }
    }
}
```

Sources: [src/state.rs:15-22]()

`State::load()` and `State::save()` manage persistence:

```rust
pub fn load() -> Result<State> {
    let path = paths::state_file()?;

    if !path.exists() {
        return Ok(State::default());  
    }
    
    let raw = std::fs::read_to_string(&path)
        .with_context(|| format!("failed to read {}", path.display()))?;

    let state = serde_json::from_str(&raw)
        .with_context(|| format!("failed for parse {}", path.display()))?;

    Ok(state)
}
```

Sources: [src/state.rs:24-40]()

```rust
pub fn save(&self) -> Result<()> {
    let path = paths::state_file()?;
    let parent = path.parent().context("Path does not have a parent")?;
    
    paths::ensure_dir(parent)?;

    let json = serde_json::to_string_pretty(self).context("failed to serialize state")?;
    
    std::fs::write(&path, json)
        .with_context(|| format!("failed to write {}", path.display()))?;

    Ok(())
}
```

Sources: [src/state.rs:43-58]()

#### Config & State File Flow Diagram

```mermaid
graph TD
  A["First run"] --> B["Config::load()"]
  B["Config::load()"] --> C["Create config.toml if missing"]
  C["Create config.toml if missing"] --> D["Read & parse config"]
  A["First run"] --> E["State::load()"]
  E["State::load()"] --> F["Return default state if missing"]
  D["Read & parse config"] --> G["App logic (wall/bar/session)"]
  F["Return default state if missing"] --> G["App logic (wall/bar/session)"]
  G["App logic (wall/bar/session)"] --> H["State::save()"]
  H["State::save()"] --> I["Write state.json"]
```

This diagram captures how configuration and state files are initialized and used across the application lifecycle.  
Sources: [src/config.rs:16-37](), [src/state.rs:24-58](), [src/wall/mod.rs:1-84](), [src/session.rs:20-30]()

---

## 5. CLI Wiring and Execution Flow

Understanding CLI wiring is important in development, as adding or modifying commands affects how the binary is used after building.

### 5.1 CLI Structure

`src/cli.rs` defines the command-line interface using `clap`:

```rust
#[derive(Parser)]
#[command(name = "rice", about = "Hyprland helpers")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Command,
}
```

Sources: [src/cli.rs:3-8]()

The subcommands are:

```rust
#[derive(Subcommand)]
pub enum Command {
    Wall {
        #[command(subcommand)]
        action: WallAction,
    },
    Bar {
        #[command(subcommand)]
        action: BarAction,
    },
    Session {
        #[command(subcommand)]
        action: SessionAction,
    },
}
```

Sources: [src/cli.rs:10-23]()

And actions:

```rust
#[derive(Subcommand)]
pub enum WallAction {
    Next,
    Prev,
    Start,
}

#[derive(Subcommand)]
pub enum BarAction {
    Restart,
}

#[derive(Subcommand)]
pub enum SessionAction {
    Start,
}
```

Sources: [src/cli.rs:25-40]()

### 5.2 Main Entry Point and Dispatch

`src/main.rs` wires the CLI to the functional modules:

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

Sources: [src/main.rs:8-21]()

This is relevant for development as new features will typically require changes in `cli.rs` and `main.rs` to expose new actions.

#### CLI Dispatch Diagram

```mermaid
graph TD
  A["User runs rice"] --> B["Cli::parse()"]
  B["Cli::parse()"] --> C["Command::Wall"]
  B["Cli::parse()"] --> D["Command::Bar"]
  B["Cli::parse()"] --> E["Command::Session"]
  C["Command::Wall"] --> F["WallAction::Next/Prev/Start"]
  D["Command::Bar"] --> G["BarAction::Restart"]
  E["Command::Session"] --> H["SessionAction::Start"]
  F["WallAction::Next/Prev/Start"] --> I["wall::next/prev/start()"]
  G["BarAction::Restart"] --> J["bar::restart()"]
  H["SessionAction::Start"] --> K["session::start()"]
```

This diagram shows how CLI arguments are dispatched to module functions.  
Sources: [src/cli.rs:3-40](), [src/main.rs:8-21]()

---

## 6. External Commands and Backend Interaction

During development, it is important to understand how `rice` interacts with external programs, as changes may require coordination with these tools.

### 6.1 Generic Command Runner

`src/cmd.rs` defines a wrapper to run external binaries:

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:1-13]()

This is used by:

- `bar::restart` to `pkill` and restart the bar.  
  Sources: [src/bar.rs:21-29]()
- `theme::apply` to run the theme command (`wallust` by default).  
  Sources: [src/theme.rs:26-48]()
- `wall::backend::set` to call specific wallpaper backends like `swww` or `hyprpaper`.  
  Sources: [src/wall/backend.rs:6-18]()

### 6.2 Wallpaper Backend Execution

`wall::backend::set` dispatches based on `backend`:

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:6-18]()

This influences development and testing, because running `rice` will attempt to invoke these external programs.

---

## 7. Wallpaper, Theme, Bar, and Session Flow (Runtime Perspective)

From a development standpoint, understanding how the modules interact at runtime helps when extending or debugging the system.

### 7.1 Wallpaper Navigation (`next`, `prev`, `start`)

`src/wall/mod.rs` defines wallpaper operations. The core function is `step(delta: isize)`:

```rust
fn step(delta: isize) -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;
    let n = images.len() as isize;

    let idx = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().position(|p| p == cur))
        .unwrap_or(0) as isize;

    let next = (idx + delta).rem_euclid(n) as usize;
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str());

    backend::set(&images[next], backend)?;
    theme::apply(&images[next], &cfg)?;
    state.wallpaper = Some(images[next].clone());
    state.backend = Some(backend.to_string());
    state.save()?;
    notification_success("Success", "Wallpaper and colors saved and set");
    println!("{}", images[next].display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:46-80]()

Public wrappers:

```rust
pub fn next() -> Result<()> {
    step(1) 
}

pub fn prev() -> Result<()> {
    step(-1) 
}
```

Sources: [src/wall/mod.rs:82-89]()

`start()` uses existing state or falls back to the first image:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    let mut state = State::load()?;
    let images = list_images(&cfg)?;

    let path = state.wallpaper
        .as_ref()
        .and_then(|cur| images.iter().find(|p| *p == cur))
        .unwrap_or(&images[0])
        .clone();
    
    let backend = state.backend
        .as_deref()
        .unwrap_or(cfg.backend.as_str())
        .to_string();

    backend::set(&path, &backend)?;
    theme::apply(&path, &cfg)?;
    state.wallpaper = Some(path.clone());
    state.backend = Some(backend);
    state.save()?;
    notification_success("Success", "Rice successfully started");
    println!("{}", path.display());
    Ok(())
}
```

Sources: [src/wall/mod.rs:90-120]()

`list_images` respects configuration (directory, extensions, sort):

```rust
fn list_images(cfg: &Config) -> Result<Vec<PathBuf>> {
    let dir = &cfg.wallpaper_dir;
    let mut images: Vec<PathBuf> = fs::read_dir(dir)?
        .filter_map(|res| res.ok())
        .map(|entry| entry.path())
        .filter(|path| {
            path.is_file() && path.extension().map_or(false, |ext| cfg.is_valid_img(&ext.to_string_lossy().to_lowercase()))
        })
        .collect();

    if images.is_empty() {
        bail!("no wallpapers in {}", dir.display());
    }

    if cfg.sort == "name" {
        images.sort();
    }
    
     Ok(images)
}
```

Sources: [src/wall/mod.rs:22-44]()

#### Wallpaper Flow Diagram

```mermaid
graph TD
  A["CLI wall next/prev/start"] --> B["Config::load()"]
  A["CLI wall next/prev/start"] --> C["State::load()"]
  B["Config::load()"] --> D["list_images()"]
  D["list_images()"] --> E["Image list"]
  C["State::load()"] --> F["Current wallpaper (optional)"]
  E["Image list"] --> G["Compute target index/path"]
  F["Current wallpaper (optional)"] --> G["Compute target index/path"]
  G["Compute target index/path"] --> H["backend::set()"]
  H["backend::set()"] --> I["theme::apply()"]
  I["theme::apply()"] --> J["Update State"]
  J["Update State"] --> K["State::save()"]
```

This diagram summarizes runtime data flow for wallpaper operations, relevant for developers when extending behavior.  
Sources: [src/wall/mod.rs:22-120](), [src/state.rs:24-58](), [src/theme.rs:24-48](), [src/wall/backend.rs:6-18]()

### 7.2 Theme Application and Bar Restart

`theme::apply` integrates theming and optional bar restart:

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Sources: [src/theme.rs:24-48]()

`Bar` and `bar::restart`:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}

impl Default for Bar {
    fn default() -> Self {
        Self {
            restart_on_theme: true,
            command: "waybar".into(),
        }
    } 
}

pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:5-29]()

#### Theme and Bar Flow Diagram

```mermaid
graph TD
  A["Wallpaper set"] --> B["theme::apply()"]
  B["theme::apply()"] --> C["cfg.theme.enable?"]
  C["cfg.theme.enable?"] --> D["Run theme cmd"] 
  D["Run theme cmd"] --> E["cfg.bar.restart_on_theme?"]
  E["cfg.bar.restart_on_theme?"] --> F["bar::restart()"]
  F["bar::restart()"] --> G["pkill bar cmd"]
  G["pkill bar cmd"] --> H["Start bar cmd"]
```

This diagram captures how theming and bar restart are triggered after a wallpaper change.  
Sources: [src/theme.rs:24-48](), [src/bar.rs:5-29]()

### 7.3 Session Startup

`session::start` is used in the Hyprland startup hook:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:20-30]()

`Session` defaults:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}

impl Default for Session {
    fn default() -> Self {
        Self {
            exec: vec!["waybar".into(), "swaync".into(), "discord".into()],
        }
    }
}
```

Sources: [src/session.rs:4-18]()

#### Session Flow Diagram

```mermaid
graph TD
  A["Hyprland start"] --> B["rice session start"]
  B["rice session start"] --> C["session::start()"]
  C["session::start()"] --> D["Config::load()"]
  D["Config::load()"] --> E["Iterate cfg.session.exec"]
  E["Iterate cfg.session.exec"] --> F["Spawn each process"]
  F["Spawn each process"] --> G["wall::start()"]
  G["wall::start()"] --> H["Set wallpaper & theme"]
```

This diagram represents how `rice` starts session programs and then initializes wallpaper and theme.  
Sources: [README.md:65-79](), [src/session.rs:20-30](), [src/wall/mod.rs:90-120]()

---

## 8. Notifications in the Workflow

While not a build-time concern, notifications are part of runtime UX and may matter during development, especially when debugging behavior.

`Notifications` struct:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}
```

Sources: [src/notifications.rs:3-10]()

Default values:

```rust
impl Default for Notifications {
    fn default() -> Self {
        Self {
            on_success: false,
            on_error: true,
        }
    }
}
```

Sources: [src/notifications.rs:12-19]()

Functions:

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}

pub fn notification_error(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("dialog-error")
        .hint(Hint::Category("transfer.error".to_string()))
        .urgency(Urgency::Critical)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:21-39]()

These are called from modules such as `wall` on successful operations.  
Sources: [src/wall/mod.rs:73-80](), [src/wall/mod.rs:111-118]()

---

## 9. Summary

The `rice` project uses a straightforward Rust-based build and installation workflow: developers rely on `cargo fmt`, `cargo clippy`, and `cargo build --release` during development, and users install the CLI with `cargo install --path .`. At runtime, `rice` creates and manages its configuration (`~/.config/rice/config.toml`) and state (`~/.cache/rice/state.json`) automatically, which is important for both testing and user setup. The `rice` binary, once installed, integrates with Hyprland via keybindings and startup hooks to manage wallpapers, theming, bar restarts, and session programs.

Understanding the interplay between the CLI (`main.rs`, `cli.rs`), configuration (`config.rs`, `paths.rs`), state management (`state.rs`), and runtime modules (`wall`, `theme`, `bar`, `session`) is essential for making modifications or extending features while keeping the build, installation, and operational workflows consistent and reliable.  
Sources: [README.md:45-94](), [src/main.rs:8-21](), [src/config.rs:9-37](), [src/state.rs:24-58](), [src/wall/mod.rs:22-120](), [src/theme.rs:24-48](), [src/bar.rs:5-29](), [src/session.rs:20-30]()

---

<a id="page-command-execution"></a>

## External Command Execution and Notifications

**Related Files**:
- `src/cmd.rs`
- `src/wall/backend.rs`
- `src/theme.rs`
- `src/bar.rs`
- `src/notifications.rs`
- `src/config.rs`

**Related Pages**:
- [Theme Application and Bar Control](#page-theme-and-bar)
- [Wallpaper Management and Backends](#page-wall-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/cmd.rs](https://github.com/Cody-will/rice/blob/master/src/cmd.rs)
- [src/wall/backend.rs](https://github.com/Cody-will/rice/blob/master/src/wall/backend.rs)
- [src/theme.rs](https://github.com/Cody-will/rice/blob/master/src/theme.rs)
- [src/bar.rs](https://github.com/Cody-will/rice/blob/master/src/bar.rs)
- [src/notifications.rs](https://github.com/Cody-will/rice/blob/master/src/notifications.rs)
- [src/config.rs](https://github.com/Cody-will/rice/blob/master/src/config.rs)
- [src/wall/mod.rs](https://github.com/Cody-will/rice/blob/master/src/wall/mod.rs)
- [src/session.rs](https://github.com/Cody-will/rice/blob/master/src/session.rs)
- [src/paths.rs](https://github.com/Cody-will/rice/blob/master/src/paths.rs)
- [src/state.rs](https://github.com/Cody-will/rice/blob/master/src/state.rs)
- [src/main.rs](https://github.com/Cody-will/rice/blob/master/src/main.rs)
</details>

# External Command Execution and Notifications

## Introduction

The `rice` project is a small Rust CLI that orchestrates wallpapers, theming, the status bar, and session startup for a Hyprland-based desktop. External command execution and notifications form the integration layer between `rice` and user-space tools such as wallpaper setters, theming engines, and bars. `rice` uses a thin wrapper around `std::process::Command` to run programs like `swww`, `hyprctl`, `wallust`, `waybar`, and `pkill`, while desktop notifications communicate success and error states to the user.  
Sources: [README.md](), [src/main.rs:1-21](), [src/cmd.rs:1-17](), [src/wall/backend.rs:1-18](), [src/theme.rs:1-34](), [src/bar.rs:1-24](), [src/notifications.rs:1-34]()

This page describes how external commands are invoked, how they are wired into wallpaper and theme management, bar control, and session startup, and how notifications are produced. It also covers relevant configuration structures that control which commands are used and when they run.  
Sources: [src/config.rs:1-39](), [src/wall/mod.rs:1-74](), [src/session.rs:1-27]()

---

## Overview of External Command and Notification Flow

At a high level, `rice` parses CLI subcommands, loads configuration and state, and then calls specific modules that may execute external commands and send notifications. Wallpaper changes can trigger theming and bar restarts, each of which may run external tools.  
Sources: [src/main.rs:1-21](), [src/wall/mod.rs:53-74](), [src/theme.rs:20-34](), [src/bar.rs:18-24](), [src/notifications.rs:18-34]()

```mermaid
graph TD
  Cli["CLI command"]
  Main["main.rs"]
  WallMod["wall module"]
  ThemeMod["theme module"]
  BarMod["bar module"]
  SessionMod["session module"]
  CmdRun["cmd::run"]
  ExtBins["External tools"]
  Notif["Desktop notifications"]

  Cli --> Main
  Main --> WallMod
  Main --> BarMod
  Main --> SessionMod
  WallMod --> ThemeMod
  ThemeMod --> BarMod
  WallMod --> Notif
  ThemeMod --> CmdRun
  BarMod --> CmdRun
  SessionMod --> ExtBins
  CmdRun --> ExtBins
```

This diagram shows how CLI commands flow into modules that may invoke `cmd::run`, spawn processes directly, and emit notifications.  
Sources: [src/main.rs:1-21](), [src/cmd.rs:1-17](), [src/wall/mod.rs:53-74](), [src/theme.rs:20-34](), [src/bar.rs:18-24](), [src/session.rs:16-27](), [src/notifications.rs:18-34]()

---

## Command Execution Abstraction (`cmd::run`)

Sources: [src/cmd.rs:1-17]()

### Function: `cmd::run`

The `cmd` module provides a single helper function, `run`, that executes an external binary with arguments and ensures it exits successfully.

```rust
pub fn run(bin: &str, args: &[&str]) -> Result<()> {
    let status = Command::new(bin)
        .args(args)
        .status()
        .with_context(|| format!("failed to start {bin}"))?;
    
    if !status.success() {
        bail!("{bin} exited with {status}");
    }

    Ok(())
}
```

Sources: [src/cmd.rs:1-17]()

**Behavior:**

| Aspect               | Description                                                                                              | Sources                       |
|----------------------|----------------------------------------------------------------------------------------------------------|-------------------------------|
| Input parameters     | `bin`: binary name or path; `args`: slice of string slices for arguments                                | [src/cmd.rs:3-5]()            |
| Process launch       | Uses `Command::new(bin).args(args).status()` to run synchronously and collect exit status               | [src/cmd.rs:3-6]()            |
| Error on spawn       | Wraps spawn errors with `anyhow::Context` message `"failed to start {bin}"`                             | [src/cmd.rs:5-6]()            |
| Exit status handling | If `status.success()` is false, returns an error via `bail!("{bin} exited with {status}")`              | [src/cmd.rs:8-10]()           |
| Success case         | Returns `Ok(())` with no additional data                                                                | [src/cmd.rs:12-14]()          |

This helper is the core primitive used by the wallpaper backend, theming, and bar modules to run external tools. It encapsulates consistent error messages and status checking.  
Sources: [src/wall/backend.rs:1-18](), [src/theme.rs:20-34](), [src/bar.rs:18-24]()

```mermaid
graph TD
  Start["Call cmd::run"]
  Build["Build Command"]
  Spawn["Spawn process"]
  Status["Get exit status"]
  OkNode["Return Ok(())"]
  ErrSpawn["Error starting"]
  ErrStatus["Non-zero exit"]

  Start --> Build
  Build --> Spawn
  Spawn --> Status
  Status --> OkNode
  Spawn --> ErrSpawn
  Status --> ErrStatus
```

The flowchart captures the control flow of `cmd::run`, including spawn and non-zero exit failures.  
Sources: [src/cmd.rs:3-14]()

---

## Wallpaper Backend Command Execution

Sources: [src/wall/backend.rs:1-22](), [src/wall/mod.rs:1-74](), [src/config.rs:1-39](), [src/state.rs:1-45]()

### Backend Selection and `backend::set`

The wallpaper backend module chooses which external tool to run based on a backend string derived from configuration or state and applies it to a specific image path.

```rust
pub fn set(path: &Path, backend: &str) -> Result<()> {
    let img_path = path.to_str().context("wallpaper path is not valid utf-8")?;
    match backend {
        "hyprpaper" => cmd::run("hyprctl", &["hyprpaper", "wallpaper", &format!("eDP-1, {img_path}")]),
        "swww" => cmd::run("swww", &["img", img_path]),
        "none" => Ok(()),
        _ => bail!("unkown backend {backend}"),
    } 
}
```

Sources: [src/wall/backend.rs:1-18]()

**Key points:**

| Behavior                        | Description                                                                                          | Sources                           |
|---------------------------------|------------------------------------------------------------------------------------------------------|-----------------------------------|
| Path encoding                   | Converts `Path` to `&str`, errors if not valid UTF-8                                                | [src/wall/backend.rs:2-3]()       |
| Backend `"hyprpaper"`           | Runs `hyprctl hyprpaper wallpaper "eDP-1, {img_path}"` via `cmd::run`                               | [src/wall/backend.rs:4-5]()       |
| Backend `"swww"`                | Runs `swww img {img_path}` via `cmd::run`                                                           | [src/wall/backend.rs:6]()         |
| Backend `"none"`                | Does nothing and returns `Ok(())`                                                                   | [src/wall/backend.rs:7]()         |
| Unsupported backend             | Returns an error `unkown backend {backend}`                                                         | [src/wall/backend.rs:8]()         |

Backend choice is determined in `wall::step` and `wall::start`:

```rust
let backend = state.backend
    .as_deref()
    .unwrap_or(cfg.backend.as_str());
backend::set(&images[next], backend)?;
```

Sources: [src/wall/mod.rs:33-40]()

```rust
let backend = state.backend
    .as_deref()
    .unwrap_or(cfg.backend.as_str())
    .to_string();
backend::set(&path, &backend)?;
```

Sources: [src/wall/mod.rs:59-66]()

Configuration for default backend is loaded from `Config`:

```rust
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:11-19]()

```mermaid
graph TD
  WallStep["wall::step / start"]
  LoadCfg["Load Config"]
  LoadState["Load State"]
  ChBackend["Choose backend"]
  CallSet["backend::set"]
  CmdRunNode["cmd::run"]
  Hyprctl["hyprctl hyprpaper"]
  Swww["swww img"]
  NoneNode["noop backend"]

  WallStep --> LoadCfg
  WallStep --> LoadState
  LoadCfg --> ChBackend
  LoadState --> ChBackend
  ChBackend --> CallSet
  CallSet --> CmdRunNode
  CmdRunNode --> Hyprctl
  CmdRunNode --> Swww
  CallSet --> NoneNode
```

This diagram shows how wallpaper commands flow through configuration/state to a specific backend implementation and external binary.  
Sources: [src/wall/mod.rs:25-40](), [src/wall/mod.rs:53-66](), [src/wall/backend.rs:1-18](), [src/config.rs:11-19](), [src/state.rs:1-27]()

### Notifications on Wallpaper Change

When a wallpaper is changed through `wall::step`, a success notification is emitted:

```rust
state.wallpaper = Some(images[next].clone());
state.backend = Some(backend.to_string());
state.save()?;
notification_success("Success", "Wallpaper and colors saved and set");
println!("{}", images[next].display());
```

Sources: [src/wall/mod.rs:35-41]()

Similarly, `wall::start` notifies on successful startup:

```rust
state.wallpaper = Some(path.clone());
state.backend = Some(backend);
state.save()?;
notification_success("Success", "Rice successfully started");
println!("{}", path.display());
```

Sources: [src/wall/mod.rs:66-72]()

---

## Theming and Bar Restart Execution

Sources: [src/theme.rs:1-34](), [src/bar.rs:1-24](), [src/config.rs:11-19](), [src/wall/mod.rs:25-40]()

### Theme Configuration and `Theme` Struct

`Theme` defines how theming is applied, including the external theme command and additional arguments.

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Theme {
    enable: bool,
    command: String,
    args: Option<Vec<String>>
}

impl Default for Theme {
    fn default() -> Self {
        Self {
            enable: true,
            command: "wallust".into(),
            args: None,
        }
    }
}
```

Sources: [src/theme.rs:1-18]()

| Field    | Type               | Default value | Role                                       | Sources                    |
|---------|--------------------|---------------|--------------------------------------------|----------------------------|
| `enable`| `bool`             | `true`        | Enables/disables theme application         | [src/theme.rs:5-7,13-17]() |
| `command`| `String`          | `"wallust"`   | External theme program to execute          | [src/theme.rs:6,14-16]()   |
| `args`  | `Option<Vec<String>>` | `None`   | Additional arguments to pass to command    | [src/theme.rs:7,14-17]()   |

The `Theme` struct is nested inside `Config`:

```rust
pub struct Config {
    pub wallpaper_dir: PathBuf,
    pub backend: String,
    pub sort: String,
    pub extensions: Vec<String>,
    pub theme: Theme,
    pub bar: Bar,
    pub session: Session,
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:11-19]()

### Function: `theme::apply`

The `apply` function runs the theme command with the wallpaper path and optional extra arguments. It also triggers a bar restart if configured.

```rust
pub fn apply(path: &Path, cfg: &Config) -> Result<()> {
    if !cfg.theme.enable {
        return Ok(());
    }
    
    let p = paths::expand_tilde(path);

    let img = p
        .to_str()
        .context("wallpaper path is not valid utf-8")?;

    let mut args: Vec<String> = vec!["run".into(), img.to_string()];
    if let Some(extra) = &cfg.theme.args {
        args.extend(extra.iter().cloned());
    }

    let args_ref: Vec<&str> = args.iter().map(String::as_str).collect();
    cmd::run(&cfg.theme.command, &args_ref)?;
    if cfg.bar.restart_on_theme {
        crate::bar::restart(cfg)?;
    }
    Ok(())
}
```

Sources: [src/theme.rs:20-34]()

**Behavior:**

| Step                      | Description                                                                                       | Sources                          |
|---------------------------|---------------------------------------------------------------------------------------------------|----------------------------------|
| Enable check              | Returns immediately if `cfg.theme.enable` is `false`                                             | [src/theme.rs:21-23]()           |
| Path normalization        | Expands `~` in wallpaper path with `paths::expand_tilde`                                         | [src/theme.rs:25](), [src/paths.rs:35-56]() |
| UTF-8 check               | Ensures wallpaper path is valid UTF-8 string                                                     | [src/theme.rs:27-28]()           |
| Argument construction     | Starts with `["run", "<img>"]`, then appends any configured extra arguments                      | [src/theme.rs:30-33]()           |
| Conversion to `&str`      | Builds a `Vec<&str>` from `Vec<String>` for use with `cmd::run`                                  | [src/theme.rs:35]()              |
| Command execution         | Runs theme binary `cfg.theme.command` with constructed args                                      | [src/theme.rs:35-36]()           |
| Optional bar restart      | Calls `bar::restart(cfg)` if `cfg.bar.restart_on_theme` is `true`                                | [src/theme.rs:36-38]()           |

```mermaid
graph TD
  Apply["theme::apply"]
  CheckEn["Check enable"]
  ExpTilde["Expand tilde"]
  Utf8["Validate UTF-8"]
  BuildArgs["Build args vec"]
  ExtraArgs["Append extra args"]
  ToRefs["Convert to &str[]"]
  RunTheme["cmd::run theme"]
  CheckBar["Check restart_on_theme"]
  RestartBar["bar::restart"]
  Done["Return Ok(())"]

  Apply --> CheckEn
  CheckEn --> ExpTilde
  ExpTilde --> Utf8
  Utf8 --> BuildArgs
  BuildArgs --> ExtraArgs
  ExtraArgs --> ToRefs
  ToRefs --> RunTheme
  RunTheme --> CheckBar
  CheckBar --> RestartBar
  CheckBar --> Done
  RestartBar --> Done
```

This diagram illustrates the sequence inside `theme::apply`, from configuration-driven checks to external calls.  
Sources: [src/theme.rs:20-38](), [src/paths.rs:35-56](), [src/bar.rs:18-24](), [src/config.rs:11-19]()

### Bar Configuration and Restart

`Bar` defines bar-related behavior and is part of `Config`:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Bar {
    pub restart_on_theme: bool,
    pub command: String,
}

impl Default for Bar {
    fn default() -> Self {
        Self {
            restart_on_theme: true,
            command: "waybar".into(),
        }
    } 
}
```

Sources: [src/bar.rs:1-16]()

| Field               | Type    | Default value | Role                                              | Sources                    |
|---------------------|---------|---------------|---------------------------------------------------|----------------------------|
| `restart_on_theme`  | `bool`  | `true`        | Controls if bar restarts after theme change       | [src/bar.rs:5-7,12-15]()   |
| `command`           | `String`| `"waybar"`    | Bar binary to kill and start                      | [src/bar.rs:6-7,13-16]()   |

The `restart` function kills the current bar process and starts a new one:

```rust
pub fn restart(cfg: &Config) -> Result<()> {
    cmd::run("pkill", &[&cfg.bar.command])?;
    std::process::Command::new(&cfg.bar.command)
        .spawn()
        .with_context(|| format!("failed to start {}", cfg.bar.command))?;
    Ok(())
} 
```

Sources: [src/bar.rs:18-24]()

**Behavior:**

| Step                   | Description                                                                | Sources                     |
|------------------------|----------------------------------------------------------------------------|-----------------------------|
| Kill existing bar      | Runs `pkill <bar_command>` via `cmd::run`                                 | [src/bar.rs:18-20]()        |
| Start new bar process  | Spawns `<bar_command>` asynchronously without waiting for completion      | [src/bar.rs:20-23]()        |
| Error handling         | Adds context `"failed to start <bar_command>"` on spawn failure           | [src/bar.rs:20-22]()        |

`theme::apply` coordinates bar restart based on the config:

```rust
if cfg.bar.restart_on_theme {
    crate::bar::restart(cfg)?;
}
```

Sources: [src/theme.rs:36-38]()

---

## Session Startup and External Commands

Sources: [src/session.rs:1-27](), [src/config.rs:11-19](), [src/wall/mod.rs:53-74]()

### Session Configuration and `Session` Struct

`Session` configures which commands are run when a session is started:

```rust
#[derive(Deserialize, Debug)]
#[serde(default)]
pub struct Session {
    pub exec: Vec<String>,
}

impl Default for Session {
    fn default() -> Self {
        Self {
            exec: vec!["waybar".into(), "swaync".into(), "discord".into()],
        }
    }
}
```

Sources: [src/session.rs:1-14]()

| Field | Type          | Default value                          | Role                            | Sources                      |
|-------|---------------|----------------------------------------|---------------------------------|------------------------------|
| `exec`| `Vec<String>` | `["waybar", "swaync", "discord"]`      | List of commands to spawn       | [src/session.rs:3-4,9-13]()  |

`Session` is part of `Config`:

```rust
pub struct Config {
    // ...
    pub session: Session,
    // ...
}
```

Sources: [src/config.rs:11-19]()

### Function: `session::start`

`session::start` runs each configured command and then delegates to wallpaper startup:

```rust
pub fn start() -> Result<()> {
    let cfg = Config::load()?;
    
    for exec in cfg.session.exec {
        std::process::Command::new(&exec)
            .spawn()
            .with_context(|| format!("failed to start {exec}"))?;
    };    

    crate::wall::start()?;
    Ok(()) 
}
```

Sources: [src/session.rs:16-27]()

**Behavior:**

| Step                     | Description                                                         | Sources                       |
|--------------------------|---------------------------------------------------------------------|-------------------------------|
| Load configuration       | Calls `Config::load()`                                              | [src/session.rs:16]()         |
| Iterate commands         | Loops over `cfg.session.exec`                                       | [src/session.rs:18-19]()      |
| Spawn processes          | Uses `Command::new(exec).spawn()` for each command, fire-and-forget | [src/session.rs:19-21]()      |
| Error context            | On spawn error, adds `"failed to start {exec}"`                     | [src/session.rs:19-21]()      |
| Start wallpaper/session  | Calls `wall::start()` after launching all session processes         | [src/session.rs:23]()         |

```mermaid
graph TD
  SessStart["session::start"]
  LoadCfg2["Load Config"]
  LoopExec["For each exec"]
  SpawnProc["Spawn process"]
  ErrSpawn2["Spawn error"]
  CallWall["Call wall::start"]
  Done2["Return Ok(())"]

  SessStart --> LoadCfg2
  LoadCfg2 --> LoopExec
  LoopExec --> SpawnProc
  SpawnProc --> ErrSpawn2
  LoopExec --> CallWall
  CallWall --> Done2
```

This flow focuses on how session startup results in multiple external program launches and then a wallpaper/theme setup.  
Sources: [src/session.rs:16-27](), [src/wall/mod.rs:53-74]()

---

## Notifications Subsystem

Sources: [src/notifications.rs:1-34](), [src/config.rs:11-19](), [src/wall/mod.rs:35-41,66-72]()

### Notifications Configuration

`Notifications` provides configuration fields indicating whether success and error notifications are enabled, and is part of `Config`.

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(default)]
pub struct Notifications {
    pub on_success: bool,
    pub on_error: bool,
}

impl Default for Notifications {
    fn default() -> Self {
        Self {
            on_success: false,
            on_error: true,
        }
    }
}
```

Sources: [src/notifications.rs:1-17]()

`Config` includes `notifications`:

```rust
pub struct Config {
    // ...
    pub notifications: Notifications,
}
```

Sources: [src/config.rs:11-19]()

Note: the provided code does not yet use `Config.notifications` to conditionally send notifications; the flags are defined but not checked in the existing call sites.  
Sources: [src/notifications.rs:1-17](), [src/wall/mod.rs:35-41,66-72]()

### Notification Functions

Two free functions generate desktop notifications via `notify_rust`.

```rust
pub fn notification_success(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("emblem-success")
        .hint(Hint::Category("transfer.complete".to_string()))
        .urgency(Urgency::Normal)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:20-31]()

```rust
pub fn notification_error(summary: &str, body: &str) {
    Notification::new()
        .appname("Rice")
        .summary(summary)
        .body(body)
        .icon("dialog-error")
        .hint(Hint::Category("transfer.error".to_string()))
        .urgency(Urgency::Critical)
        .show()
        .unwrap();
}
```

Sources: [src/notifications.rs:33-34]()

| Function                | Use case              | Icon             | Category hint             | Urgency           | Sources                         |
|-------------------------|-----------------------|------------------|---------------------------|-------------------|---------------------------------|
| `notification_success`  | Success notifications | `"emblem-success"`| `"transfer.complete"`     | `Urgency::Normal` | [src/notifications.rs:20-31]() |
| `notification_error`    | Error notifications   | `"dialog-error"` | `"transfer.error"`        | `Urgency::Critical`| [src/notifications.rs:33-34]() |

### Where Notifications Are Used

The wallpaper module uses `notification_success` to confirm operations to the user:

- On wallpaper step:

```rust
notification_success("Success", "Wallpaper and colors saved and set");
```

Sources: [src/wall/mod.rs:38-40]()

- On `wall::start`:

```rust
notification_success("Success", "Rice successfully started");
```

Sources: [src/wall/mod.rs:69-71]()

```mermaid
graph TD
  WallOps["Wallpaper ops"]
  NotifCall["notification_success"]
  NotifyRust["notify_rust lib"]
  Desktop["User desktop"]

  WallOps --> NotifCall
  NotifCall --> NotifyRust
  NotifyRust --> Desktop
```

This diagram abstracts how wallpaper operations surface feedback to the user through the notifications module and the `notify_rust` crate.  
Sources: [src/wall/mod.rs:35-41,66-72](), [src/notifications.rs:20-34]()

---

## Configuration and Path Handling for External Commands

Sources: [src/config.rs:1-39](), [src/paths.rs:1-56](), [src/theme.rs:20-34](), [src/wall/mod.rs:1-24]()

### Config Loading and Defaults

`Config::load` is responsible for reading `config.toml`, creating it from a built-in default if missing, and normalizing paths:

```rust
const DEFAULT: &str = include_str!("../examples/config.toml");

impl Config {
    pub fn load() -> Result<Config> {
        let path = paths::config_file()?;

        if !path.exists() {
            let parent = path.parent().context("Config path has no parent")?;
            paths::ensure_dir(parent)?;
            std::fs::write(&path, DEFAULT)
                .with_context(|| format!("failed to write {}", path.display()))?;
        }

        let raw = std::fs::read_to_string(&path)
            .with_context(|| format!("failed to read {}", path.display()))?;

        let mut cfg: Config = toml::from_str::<Config>(&raw)
            .with_context(|| format!("failed to parse {}", path.display()))?;

        cfg.wallpaper_dir = paths::expand_tilde(&cfg.wallpaper_dir);

        Ok(cfg)
    }
}
```

Sources: [src/config.rs:21-39]()

This ensures external command configuration for wallpaper directories, theme, bar, and session commands is always available and that any `~` in `wallpaper_dir` is resolved.  
Sources: [src/config.rs:11-19](), [src/paths.rs:35-56]()

### Path Utilities

`paths::expand_tilde` is used by `Config::load` and `theme::apply` to ensure paths used by external commands are correctly resolved:

```rust
pub fn expand_tilde(path: &Path) -> PathBuf {
    let raw = path.to_string_lossy();

    if raw == "~" {
        return home_dir().unwrap_or_else(|| PathBuf::from(raw.as_ref()));
    }

    if let Some(rest) = raw.strip_prefix("~/") {
        let mut home = home_dir().unwrap_or_else(|| PathBuf::from("~"));
        home.push(rest);
        return home;
    }

    path.to_path_buf()
}
```

Sources: [src/paths.rs:35-56]()

`theme::apply` uses this helper before constructing the command arguments:

```rust
let p = paths::expand_tilde(path);
```

Sources: [src/theme.rs:24-25]()

---

## State Management Around Commands

Sources: [src/state.rs:1-45](), [src/wall/mod.rs:1-74]()

While not executing external commands directly, the `State` module is closely tied to when and how commands are called, particularly for wallpaper backends.

`State` is persisted in `~/.cache/rice/state.json` and tracks:

```rust
pub struct State {
    pub wallpaper: Option<PathBuf>,
    pub backend: Option<String>,
}
```

Sources: [src/state.rs:7-13]()

`State::load` and `State::save` manage reading and writing this file.  
Sources: [src/state.rs:19-45]()

`wall::step` and `wall::start` update and use this state to determine which wallpaper and backend to use:

- In `step`:

```rust
let idx = state.wallpaper
    .as_ref()
    .and_then(|cur| images.iter().position(|p| p == cur))
    .unwrap_or(0) as isize;

let next = (idx + delta).rem_euclid(n) as usize;
let backend = state.backend
    .as_deref()
    .unwrap_or(cfg.backend.as_str());

backend::set(&images[next], backend)?;
theme::apply(&images[next], &cfg)?;
state.wallpaper = Some(images[next].clone());
state.backend = Some(backend.to_string());
state.save()?;
```

Sources: [src/wall/mod.rs:25-38]()

- In `start`:

```rust
let path = state.wallpaper
    .as_ref()
    .and_then(|cur| images.iter().find(|p| *p == cur))
    .unwrap_or(&images[0])
    .clone();
    
let backend = state.backend
    .as_deref()
    .unwrap_or(cfg.backend.as_str())
    .to_string();

backend::set(&path, &backend)?;
theme::apply(&path, &cfg)?;
state.wallpaper = Some(path.clone());
state.backend = Some(backend);
state.save()?;
```

Sources: [src/wall/mod.rs:55-67]()

This ensures that external wallpaper and theme commands are consistent across restarts and that the selected backend persists.  
Sources: [src/state.rs:7-13,19-45](), [src/wall/backend.rs:1-18]()

---

## CLI Integration and Command Routing

Sources: [src/main.rs:1-21](), [src/cli.rs:1-36](), [src/wall/mod.rs:53-74](), [src/bar.rs:18-24](), [src/session.rs:16-27]()

`main` wires CLI subcommands into module functions that perform external actions:

```rust
fn main() -> Result<()> {
    match Cli::parse().command {
        Command::Wall { action } => match action {
            WallAction::Next => wall::next()?,
            WallAction::Prev => wall::prev()?,
            WallAction::Start => wall::start()?,
        },
        Command::Bar { action } => match action {
            BarAction::Restart => bar::restart(&Config::load()?)?, 
        },
        Command::Session { action } => match action {
            SessionAction::Start => session::start()?,
        }
    }
    Ok(())
}
```

Sources: [src/main.rs:9-21]()

The CLI structure:

```rust
#[derive(Parser)]
#[command(name = "rice", about = "Hyprland helpers")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Command,
}

#[derive(Subcommand)]
pub enum Command {
    Wall {
        #[command(subcommand)]
        action: WallAction,
    },
    Bar {
        #[command(subcommand)]
        action: BarAction,
    },
    Session {
        #[command(subcommand)]
        action: SessionAction,
    },
}
```

Sources: [src/cli.rs:1-20]()

```mermaid
graph TD
  UserCmd["User CLI input"]
  Clap["clap parsing"]
  CmdEnum["Command enum"]
  WallAct["WallAction"]
  BarAct["BarAction"]
  SessAct["SessionAction"]
  WallFn["wall::next/prev/start"]
  BarFn["bar::restart"]
  SessFn["session::start"]

  UserCmd --> Clap
  Clap --> CmdEnum
  CmdEnum --> WallAct
  CmdEnum --> BarAct
  CmdEnum --> SessAct
  WallAct --> WallFn
  BarAct --> BarFn
  SessAct --> SessFn
```

This diagram highlights the top-level routing from external CLI inputs to internal functions that perform external command execution and notifications.  
Sources: [src/cli.rs:1-36](), [src/main.rs:9-21](), [src/wall/mod.rs:53-74](), [src/bar.rs:18-24](), [src/session.rs:16-27]()

---

## Summary

`rice` centralizes external command execution through the `cmd::run` helper and module-specific use of `std::process::Command`. Wallpaper backends (`hyprpaper`, `swww`, or `none`) are selected from configuration and state and invoked via `backend::set`. The theming pipeline uses a configurable `Theme` struct to run a theme command (default `wallust`) and can restart the bar (default `waybar`) after each theme application. Session startup spawns a configurable list of processes and then starts wallpaper and theme setup. Notifications use `notify_rust` to signal success (and are prepared for error signalling) with configurable flags in `Config`, and are currently used by wallpaper operations to confirm changes and startup. Together, these components provide a cohesive mechanism for integrating `rice` with external desktop tooling and for surfacing operation status to the user.  
Sources: [src/cmd.rs:1-17](), [src/wall/backend.rs:1-18](), [src/theme.rs:1-34](), [src/bar.rs:1-24](), [src/session.rs:1-27](), [src/notifications.rs:1-34](), [src/config.rs:11-39](), [src/wall/mod.rs:25-41,53-72](), [src/state.rs:7-13,19-45](), [src/main.rs:9-21]()
