# Cleanup pass

Verified with javac against the repo's own classpath: the set of compile errors is identical
before and after (the only errors are libraries missing from the offline check: gson, netty,
vecmath, jsr305, unshaded jackson). Unit tests were not run (no JUnit offline).

## Fixed (real defects)
- Reskin browser **Remove** button always removed the TOP pack, ignoring the pack you selected
  on the right. It now removes the selected pack (top one if nothing is selected).
- Bottom-bar buttons had their layout duplicated in the click handler and the renderer;
  both now use one set of `BTN_*` constants and helpers, so clicks always match the drawing.
- In-game guide pages told players "Right-click a girl to open her editor" and mentioned a
  "Legacy" button; both now describe what the wand really opens.

## Menu clarity
- "Legacy" -> **Wardrobe**, "Body" -> **Sliders** (buttons, status messages, README, docs, guide).
- Class javadoc and docs/systems/gui.md now describe the real click behaviour.

## Cleanup
- ReskinBrowserScreen: two ~25-line copies of the "find/create girl" code merged into
  `girlForActiveChip()`; dead `x ? "Move up" : "Move up"` ternaries removed; fully-qualified
  names replaced with imports.
- NpcEditorWandItem: the "held wand" check (3 copies) -> `heldWand()`; imports tidied; javadoc fixed.
- Removed `DeprecatedCheckForUpdates` (empty class registered on the event bus, ran every client tick).
- Removed 11 jars from `lib/` that are byte-identical to their `lib-repo/` copies (-25 MB).
- .gitignore: added .vscode/, *.log, hs_err_pid*, run/.

## Looked at and left alone
- Bone/egg: `KoboldEggProjectileEntity` never references any bone class; nothing to untangle.
- `BodyParts.CUSTOM_BONE_CACHE` is a static map keyed by renderer and never cleared
  (small leak if renderers are recreated). Not fixed: needs in-game testing.
