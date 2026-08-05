<div align="center">

```text
╔═╗┌┬┐┬┬    ╔╗ ┬─┐┌─┐┌┬┐┌─┐┌┐┌
║╣ │││││    ╠╩╗├┬┘│ ││││├─┤│││
╚═╝┴ ┴┴┴─┘  ╚═╝┴└─└─┘┴ ┴┴ ┴┘└┘
```

# emilbroman.me

**A personal website disguised as a terminal.**

[![Live site](https://img.shields.io/badge/live-emilbroman.me-7aa2f7?style=flat-square)](https://emilbroman.me)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.5-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-2.7-646cff?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Nix](https://img.shields.io/badge/dev%20shell-Nix-5277c3?style=flat-square&logo=nixos&logoColor=white)](https://nixos.org/)

<kbd>type</kbd> · <kbd>explore</kbd> · <kbd>press Enter ↵</kbd>

</div>

---

The browser becomes a small Unix-like shell: commands are parsed and executed in
TypeScript, the address bar tracks the current directory, and static files become
a browsable virtual filesystem. It is part portfolio, part toy shell, and part
love letter to learning things by poking at them.

> **Curious?** Visit [emilbroman.me](https://emilbroman.me), run `cat README.txt`,
> then see where the filesystem takes you.

## Quick start

The reproducible route uses the included Nix flake:

```console
$ nix develop
$ yarn
$ yarn start
```

Open the URL printed by Vite—typically <http://localhost:3000>—and start typing.

<details>
<summary><strong>Without Nix</strong></summary>

You need Node.js, Yarn, and—only for the production build—Pandoc plus a LaTeX
distribution capable of producing PDFs.

```console
$ yarn
$ yarn start
```

</details>

## Try the terminal

```sh
pwd
ls
cat README.txt
open CV.pdf
open links/github.url
compgen -c
echo "hello from the browser"
set THEME=terminal
env
```

| Command | What it does | Example |
| :-- | :-- | :-- |
| `cat` | Prints one or more files | `cat README.txt` |
| `cd` | Changes directory and updates the URL | `cd links` |
| `compgen` | Lists supported commands | `compgen -c` |
| `echo` | Writes its arguments | `echo hello` |
| `env` | Prints the shell environment | `env` |
| `ls` | Lists directory contents | `ls .` |
| `open` | Opens `.url`, `.txt`, `.md`, or `.pdf` files | `open CV.pdf` |
| `pwd` | Prints the current directory | `pwd` |
| `set` | Sets an environment variable | `set NAME=Emil` |

> [!TIP]
> The path in the browser's address bar is the shell's working directory. That
> means navigation is linkable and the Back button remains useful.

## How it fits together

```mermaid
flowchart LR
    A[Keyboard input] --> B[KeyboardController]
    B --> C[Terminal]
    C --> D[ShellScriptParser]
    D --> E{Command}
    E --> F[Virtual filesystem]
    E --> G[DOMDisplay]
    F --> H[Static files + index.json]
    G --> I[Browser terminal]
```

The main pieces are deliberately small:

1. **Input** — `KeyboardController` translates browser events into terminal
   actions.
2. **Parsing** — `ShellScriptParser` turns the prompt into executable command
   calls.
3. **Execution** — command classes receive a shared environment containing the
   filesystem, display, variables, and command registry.
4. **Output** — `DOMDisplay` renders colored chunks, line breaks, and a blinking
   cursor.
5. **Navigation** — `URLTrackedFileSystemLocation` keeps `PWD` aligned with the
   page URL.

```text
.
├── Commands/          # Built-in shell commands
├── Controller/        # Keyboard and event handling
├── Display/           # Terminal output rendered into the DOM
├── FileSystem/        # URL-backed virtual filesystem
├── ShellScript/       # Parser and executable shell syntax
├── public/            # Files exposed inside the terminal
├── Terminal.ts        # Shell orchestration and prompt lifecycle
└── create-indices.js  # Generates directory manifests for production
```

## Building

```console
$ yarn build
```

The build has three stages:

- [x] Vite compiles the site into `dist/`.
- [x] Pandoc renders `public/CV.md` as `dist/CV.pdf`.
- [x] `create-indices.js` recursively writes `index.json` manifests so `ls` can
  discover static files over HTTP.

To build the production container instead:

```console
$ docker build -t emilbroman-me .
$ docker run --rm -p 8080:80 emilbroman-me
```

> [!NOTE]
> The development server serves files directly, while the production filesystem
> relies on generated directory indices. Run the complete `yarn build` command
> when testing the contents of `dist/`.

## Adding a command

Implement the `Command` interface, then register the instance in `index.ts`.

```ts
import { Command, Environment } from "./Command";

export class HelloCommand implements Command {
  readonly name = "hello";

  async execute(env: Environment, ...args: string[]) {
    const subject = args.join(" ") || "world";
    env.display.write([`Hello, ${subject}!`]);
    env.display.breakLine();
  }
}
```

The command will then appear in `compgen -c` automatically.

## Project notes

| Property | Value |
| --: | :-- |
| Language | TypeScript |
| Bundler / dev server | Vite |
| Package manager | Yarn |
| Reproducible environment | Nix flake |
| Document pipeline | Markdown → Pandoc → PDF |
| Production server | nginx in a multi-stage Docker image |

<details>
<summary><strong>Why a terminal?</strong></summary>

Because a portfolio does not have to be a grid of cards. A prompt rewards
curiosity, makes the source material part of the interface, and turns ordinary
navigation into a tiny puzzle. Also: terminals are nice.

</details>

---

### Markdown renderer corner

This README intentionally exercises a broad slice of Markdown: headings, links,
images, badges, tables, task lists, fenced code, syntax highlighting, diagrams,
blockquotes, alerts, collapsible HTML, keyboard keys, and footnotes.[^renderer]

You should also see **bold**, *italic*, ***both***, ~~obsolete text~~,
`inline code`, <mark>highlighting</mark>, H<sub>2</sub>O, x<sup>2</sup>, an
escaped \*asterisk\*, and an em dash—without anything feeling entirely gratuitous.

[^renderer]: If all of those render cleanly, the renderer is having a pretty good
    day. Mermaid diagrams and GitHub-style alerts may require optional extensions.

<div align="center">

Made by [Emil Broman](https://github.com/emilbroman) with TypeScript, curiosity,
and a blinking cursor.

`/ $ █`

</div>
