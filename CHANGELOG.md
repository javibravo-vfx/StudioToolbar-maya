# Changelog

## 0.2.0
- **Pipeline Setup unified** with Nuke, Maya, Houdini and Blender — same pages, same file:
  - **Project**: root, prefix and **folder filters** like VFX Explorer — Sequence Show `[0-9]*` / Hide
    (3D, SOURCE…), Shot Show `{project}_*` / Hide. Wildcards `* ? [0-9]`, `{project}`; clear Show to list
    every folder, so any studio layout works. The dropdowns follow them.
  - **Departments** (new, between Project and Tasks): the folders next to 3D (Comp, DMP…), each with
    tasks or straight to its folders, a ticked master folder and folders inside it; plates folder (`_input`).
  - **Tasks**: pick the department; its tasks, the folders inside every task (tick the master folder)
    and what goes inside the master per task — the old Folders page lives here now.
  - **Output**: snapshots and frame separator, with a 1001 example.
- Shared core 0.5.1 (`stm_pipeline.py`, `stm_qt.py`, same as Nuke): faster folder listing on network drives.

## 0.1.11
- No empty strip under the toolbar after closing and re-opening it: the extra room Maya gives the
  re-created dock goes back to the viewports.
- The STM button removes and rebuilds the dock instead of hiding it; tab row hidden, exact bar height.
- OPEN uses the OS file dialog (like SAVE).
- Lighter background check (every 2 s, only when something changed, nothing when hidden).
- Setup: previews debounced, project scan cached per root/prefix — no freeze on network drives.
- `install_shelf()` creates its own **StudioToolbar** shelf tab.

## 0.1.0
- First Maya version: dock under the Shelf, Set Project, + task, folders, OPEN ▾ / SAVE ▾ with
  versions, GET, PATHS as file rules (kept in the scene), SET RENDER + SHOT NAME, RESET,
  Pipeline Setup shared with Max / Houdini / Blender.
