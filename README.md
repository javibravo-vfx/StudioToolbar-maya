<div align="center">
  <img src="assets/icon256.png" width="96" alt="Studio Toolbar logo">
  <h1>Studio Toolbar for Maya</h1>
  <p><strong>A pipeline toolbar for Maya, under the Shelf: projects, shots, versions, paths and renders.</strong></p>
</div>

## Download

| Maya | Download |
| :--- | :--- |
| Maya 2022 or newer | **[Download Studio Toolbar for Maya — ZIP](https://github.com/javibravo-vfx/StudioToolbar-maya/releases/latest)** |

1. Unzip it and copy its `StudioToolbar-maya` folder's contents to the studio drive, e.g. `T:\.studio-toolbar\maya\`.
2. Copy `modules\StudioToolbar.mod` to `Documents\maya\modules\` (it points to `T:/.studio-toolbar/maya`; edit it if your share is elsewhere) and restart Maya.
3. Once, in the Script Editor's **Python** tab:
   ```python
   import studiotoolbar_maya; studiotoolbar_maya.install_shelf()
   ```
   The **STM** button on the new **StudioToolbar** shelf docks the toolbar under the Shelf.

Nothing else to install. Set your root, project prefix and folder layout in **⚙ Pipeline Setup**.

**Part of Studio Toolbar** — also for [3ds Max](https://github.com/javibravo-vfx/StudioToolbar-max), [Houdini](https://github.com/javibravo-vfx/StudioToolbar-houdini), [Blender](https://github.com/javibravo-vfx/StudioToolbar-blender) and [Nuke](https://github.com/javibravo-vfx/StudioToolbar-nuke), with the same pipeline settings.

## Features

- **Pipeline navigation** — Project › Sequence › Shot › Task dropdowns, read from disk; sets Maya's project; **+** creates task folders.
- **Versioned scenes** — open recent versions, save the next one in one click (`.ma` / `.mb`); GET reads the shot from the open scene.
- **Paths** — scenes, textures, playblasts, renders and caches as file rules, saved in the scene.
- **Set Render** — output to the task's publish folder, versioned with the scene, render layers in subfolders.
- **One Pipeline Setup** — folder filters, departments, tasks and outputs for any studio layout, shared by every Studio Toolbar.

## Screenshots

**Toolbar**

![Studio Toolbar for Maya — Toolbar](docs/toolbar.png)

---

[User guide](docs/USER-GUIDE.md) · [Release notes](https://github.com/javibravo-vfx/StudioToolbar-maya/releases)

Created by **Javi Bravo**.

---

<p align="center">If this keeps your Maya pipeline tidy and you'd like to support the project, buy me a coffee! ☕</p>

<p align="center">
  <a href="https://ko-fi.com/R6R51FQ52H"><img src="assets/kofi-support.svg" width="212" alt="Support me on Ko-fi"></a>
</p>
