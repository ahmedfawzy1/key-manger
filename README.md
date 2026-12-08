# Key Manager

An offline manager for the secrets in your `.env` files. It is a single HTML file: open it in a browser, set a master password, and keep the API keys and passwords of every project in one encrypted place.

Nothing is installed and nothing is sent anywhere. The page blocks all network access for itself.

## Getting started

1. Open `key-manager.html` in Chrome or Edge (double-click it).
2. Choose a master password and where the vault should live, then click **Create vault**.
3. Add a project in the box at the bottom left. It starts with a `development` and a `production` environment.
4. Type a key and a value in the last row of the table and press **Enter**.

There is no password recovery. If you forget the master password, the secrets cannot be read again.

## What you can do

- Keep many projects, each with its own environments (development, staging, production, and so on).
- Show, copy, edit and delete single secrets. Values stay hidden until you ask to see them.
- Search key names and project names across the whole vault.
- Import a `.env` file, and copy or download an environment as a `.env` file.
- Lock the vault by hand, or let it lock itself after a period of no activity (10 minutes by default).

Environments with "prod" or "live" in their name get a red dot, as a reminder to be careful.

## Where the vault is stored

You choose one of two places when you create a vault.

| Place | How it works | Browsers |
| --- | --- | --- |
| A file on this computer | You pick a `.db` file. Every change is saved to it straight away. Back it up like any other file. | Chrome, Edge |
| Inside the browser | The vault is kept in the browser's own storage. Clearing browser data deletes it, so download backups from **Settings**. | Any current browser |

The vault is a normal SQLite database, so the `.db` file can be opened with any SQLite tool.

To move to another computer, copy `key-manager.html` and your `.db` file, then choose **Open an existing vault file**.

## Security

- Every secret **value** is encrypted with AES-256-GCM. Each value gets its own random 12-byte IV.
- The encryption key comes from your master password through PBKDF2-SHA256 with 600,000 iterations and a random 16-byte salt.
- The key and any values you have revealed exist only in memory. Locking the vault discards them.
- Project names, environment names and key names are **not** encrypted. Someone who gets the `.db` file can see that you have a `STRIPE_SECRET_KEY`, but not what it is.
- The page's Content Security Policy is `default-src 'none'`, so it cannot load or send anything over the network.
- Copied values stay on the clipboard until you copy something else.

## Importing and exporting `.env` files

To import into the environment you have open, do any of these:

- Click **Import .env file**.
- Drop a `.env` file anywhere on the project view.
- Paste the whole text of a `.env` file into the `NEW_KEY` box.

Keys that already exist are overwritten with the imported value. Quoted values, `export` prefixes, comments and multi-line values in double quotes are understood.

To export, use **Copy as .env** or **Download .env**. The download is named `project.environment.env`.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `/` or `Ctrl`+`K` | Jump to search |
| `Enter` | Save the row you are typing in |
| `Shift`+`Enter` | Add a line break to a value |
| `Esc` | Cancel an edit or rename, or clear the search |

Delete buttons need a second click within 3 seconds to confirm.

## Files in this folder

| File | What it is |
| --- | --- |
| `key-manager.html` | The whole app: styles, code, and the SQLite engine. |
| `*.db` | Your vault, if you chose to keep it as a file. Do not share it or commit it to a public repository: key names are readable. |
| `README.md` | This file. |

## How the code is organised

Everything is in `key-manager.html`, in this order:

1. **Styles**, in commented sections (colours, controls, sidebar, secrets table, settings, and so on).
2. **The app script**, in 16 numbered sections listed in the comment at its top: constants, encryption, storage, saving, rendering, button actions, form handlers and start-up.
3. **sql.js 1.13.0** (SQLite compiled to WebAssembly, MIT licence), followed by its WebAssembly program as one very long line of base64 text. This part is third-party code and is not meant to be edited by hand.

The script follows one pattern throughout. Handlers change `state` and the database, then call a render function that redraws the page from `state`. A button with `data-action="name"` runs `actions[name]`, and a form with `data-form="name"` runs `formHandlers[name]`.

The database has four tables:

| Table | Holds |
| --- | --- |
| `meta` | Vault settings: salt, iteration count, password verifier, auto-lock time |
| `projects` | Project names |
| `environments` | The environments of each project, in tab order |
| `secrets` | Key names and their encrypted values |

### A note on the name

The app was first called Env Vault. Two internal names still say `env-vault`: the password verifier text and the browser storage name. They are marked `DO NOT RENAME` in the code, because changing them would lock existing vaults or make the browser forget them. To change the name shown on screen, edit `APP_NAME` in the script and the `<title>` at the top of the file.
