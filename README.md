# To-Do App

A minimal, self-contained to-do app — one HTML file, no dependencies, no build step.

## Features

- **Add tasks** — type and press Enter or click Add
- **Complete tasks** — checkbox marks them done with a strikethrough
- **Delete tasks** — ✕ button removes a task
- **Filter view** — All / Active / Done tabs
- **Clear completed** — one click removes all done tasks
- **Persistent storage** — tasks survive browser close via `localStorage`
- **Dark mode** — respects the OS preference automatically
- **Mobile-friendly** — responsive layout, large tap targets

## Usage

Open `index.html` in any modern browser. No server required.

## Technical notes

- Pure HTML/CSS/JS — zero frameworks, zero dependencies
- All state lives in `localStorage` under the key `todo_tasks`
- XSS-safe: task text is HTML-escaped before rendering
