# Custom `layers.js` for SquadJS

A drop-in replacement for the default SquadJS `layers.js` file.

By default, SquadJS pulls its layer list from the official Squad layer data, which means **modded or custom layers are not recognized**. Symptoms include missing layer names in logs, broken map voting, and plugins that fail to detect the current layer. This file fixes that by adding the missing layer definitions.

> **Note:** Replace the placeholder text below (marked with `<>`) with details specific to your project before publishing.

---

## Requirements

- A working [SquadJS](https://github.com/Team-Silver-Sphere/SquadJS) installation
- SquadJS version `<x.x.x>` or newer
- `<Any mod(s) this file adds support for, e.g. Middle East Escalation>`

---

## Installation

1. **Stop SquadJS.** Do not edit files while it is running.

2. **Back up the original file.** Navigate to your SquadJS folder and rename the existing file so you can restore it later:

   ```
   SquadJS/squad-server/layers/layers.js  →  layers.js.backup
   ```

3. **Download `layers.js`** from this repository.

   Click the file above, then click the **Download raw file** button (the download icon in the top-right of the file view).

4. **Place it in the correct folder.** Copy the downloaded file into:

   ```
   SquadJS/
   └── squad-server/
       └── layers/
           └── layers.js   ← put it here
   ```

   Make sure the filename is exactly `layers.js` — not `layers(1).js` or `layers.js.txt`.

5. **Point the config at `gc.json` using the RAW URL** (see below).

6. **index.js must be installed or replaced inside:**

  ```
   SquadJS/
   └── squad-server/
       └── index.js   ← put it here
   ```

7. **Restart SquadJS.**

---

## ⚠️ Important: `gc.json` must be the RAW URL

The bot reads layer, item, and faction data from `gc.json`. You must reference it using the **raw** GitHub URL:

```
https://raw.githubusercontent.com/<your-user>/<your-repo>/main/gc.json
```

**Do not** use the normal repository link:

```
❌ https://github.com/<your-user>/<your-repo>/blob/main/gc.json
```

That address serves a full web page, not the file itself. The bot receives HTML instead of JSON, fails to parse it, and will not recognize any layers, items, or other entries — usually silently, or with a parse error in the console.

**How to get the raw URL:** open `gc.json` in this repository and click the **Raw** button in the top-right of the file view. Copy the address from your browser's address bar — it will start with `raw.githubusercontent.com`.

Paste that address into your SquadJS config where the data source is defined, for example:

```json
"gcSource": "https://raw.githubusercontent.com/<your-user>/<your-repo>/main/gc.json"
```

A correct raw URL returns plain JSON starting with `{` when opened in a browser. If you see a styled page with the repository header and a file listing, you have the wrong link.

---

## Verifying it worked

After restarting, check your SquadJS console output. You should see the layer list load without errors, and `<the modded layers>` should now appear by name instead of showing as unknown.

If you use a plugin that reports the current layer in Discord, load one of the custom layers in-game and confirm the correct name is displayed.

---

## Troubleshooting

**SquadJS crashes on startup with a syntax error**
The file was likely corrupted during download or saved with the wrong extension. Re-download it using the **Download raw file** button rather than copy-pasting from the browser.

**Layers still show as unknown**
Confirm the file is in `squad-server/layers/` and not in the root SquadJS folder. Also confirm SquadJS was fully stopped and restarted, not just reloaded.

**Nothing is recognized — no layers, no items**
Almost always the `gc.json` link. Check that it points to `raw.githubusercontent.com` and not `github.com`. See the section above.

**I want to go back to the default**
Delete this `layers.js` and rename `layers.js.backup` back to `layers.js`.

---

## Updating

This file may need to be re-applied after updating SquadJS, since updates can overwrite `layers.js`. Check back here for a newer version after each SquadJS update.

---
