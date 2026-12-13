# ProjectCraft in WebOS

Open **Management → People & Projects → ProjectCraft**. Choose **New Task**, then double-tap or double-click its **Task Name** cell. Replace the name and press **Enter**. For example, add “Prepare slides” and a second task for the rehearsal.

## Work with a plan

- Use the arrow keys to move between cells, **F2** to edit and **Escape** to cancel a cell edit. **Insert** adds a task above the selected row.
- Choose **Save** in the footer. Pick a folder and enter a name such as “Workshop”. Choose **Open** to return to the `.projectcraft` file. **Save As** makes a separate copy.
- Choose **Help** in the footer for more guidance. Press **Escape** to close it. Guests use temporary Files. Save changes before transferring files to an account.

If the close prompt appears, **Keep editing** returns to the plan. **Discard changes** abandons unsaved work. If a save fails, keep the editor open, check Files and retry. Avoid slashes and colons in names. If someone changed the file, choose **Save As** and another name. Save again if you edited the plan while saving.

If the plan fails to open from Files, close that window and reopen the file from Files.

## Browser checks

| Chromium renderer | Viewport widths | Sample task |
| --- | --- | --- |
| Intel UHD 620 | 390 and 1366 px | Create, name, save, reopen and extend a plan |
| SwiftShader software rendering | 390, 820 and 1366 px | Same workflow |

These isolated checks used the real editor with simulated storage and prompts. They covered an invalid name, a failed write, retry and reopening. The editor rejected a file handoff during unsaved work. The tests checked the saved task names and reopened the plan twice. Chromium reported a WebGPU initialization warning. The measured canvas used WebGL and the workflow completed on both renderers.

Small-screen tests used touch emulation. Real phone keyboards, account storage, actual file transfer, large plans and export still need testing. The editor has no registered desktop command for this workflow.

## Integration sources

This branch updates the locked serde_json dependency from 1.0.154 to 1.0.157. The WebOS package uses JavaScript and WebAssembly rebuilt from this app’s Rust sources and locked dependencies. It includes the updated dependency notices.

[Desktop](https://github.com/CC-David-CC/desktop/tree/webos/editor-save-recovery-20261213/active-system/webos-app-bridges/projectcraft) supplies the file controls, help and save feedback. [WebOS](https://github.com/CC-David-CC/WebOS/tree/webos/editor-save-recovery-20261213) pins the app and Desktop revisions. The app component and the `browserStudioSources` entry in the release manifest identify the same app revision for this build.

## Rebuild the browser editor

Use Linux x86-64, Rust 1.100.1 with the `wasm32-unknown-unknown` target and wasm-bindgen CLI 0.2.129. Install the dependencies in the lockfile with `cargo fetch --locked`. Start each build with a fresh target directory. The two independent release builds used path remapping to keep local directory names out of the package.

From the repository root, with `CARGO_TARGET_DIR` set to the new build directory, run the following commands.

~~~sh
cargo build --locked --offline --release --lib --target wasm32-unknown-unknown -p projectcraft
wasm-bindgen --target web --no-typescript --out-name projectcraft --out-dir native "$CARGO_TARGET_DIR/wasm32-unknown-unknown/release/projectcraft.wasm"
~~~

Compare the two runs with `sha256sum native/projectcraft.js native/projectcraft_bg.wasm`. The JavaScript and WebAssembly each matched across the two clean builds. WebOS packages the pair with the Desktop bridge and the license notices.
