
## Install

1. Download **StudioToolbar-maya-VERSION.zip** below, unzip it and copy its `StudioToolbar-maya` folder's contents to the studio drive, e.g. `T:\.studio-toolbar\maya\`.
2. Copy `modules\StudioToolbar.mod` to `Documents\maya\modules\` (it points to `T:/.studio-toolbar/maya`; edit it if your share is elsewhere) and restart Maya.
3. Once, in the Script Editor's **Python** tab:
   ```python
   import studiotoolbar_maya; studiotoolbar_maya.install_shelf()
   ```
   The **STM** button on the new **StudioToolbar** shelf docks the toolbar under the Shelf.

Nothing else to download. The defaults are Wanka's setup; other studios set the root, prefix and folder filters in ⚙ ▸ Pipeline Setup.
Settings are saved per user in `~/.studio-toolbar/`, shared with the other Studio Toolbars.
