
## Install

1. Download **StudioToolbar-maya-VERSION.zip** below, unzip it and copy its `StudioToolbar-maya` folder's contents to the studio drive, e.g. `T:\.studio-toolbar\maya\`.
2. Copy `modules\StudioToolbar.mod` to `Documents\maya\modules\` (it points to `T:/.studio-toolbar/maya`; edit it if your share is elsewhere) and restart Maya.
3. Once, in the Script Editor's **Python** tab:
   ```python
   import studiotoolbar_maya; studiotoolbar_maya.install_shelf()
   ```
   The **STM** button on the new **StudioToolbar** shelf docks the toolbar under the Shelf.

Nothing else to download. The folder filters are off by default, so any studio layout lists every folder; set the root, prefix and filters in ⚙ ▸ Pipeline Setup (*Load example* fills it with a ready-made studio setup).
Settings are saved per user in `~/.studio-toolbar/`, shared with the other Studio Toolbars.
