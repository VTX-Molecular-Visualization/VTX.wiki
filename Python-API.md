# Python API

VTX embeds a Python interpreter. Scripts drive VTX through the `vtx` module: load systems, change representations and colors, move the camera, play trajectories and take snapshots.

## Running Python

| Where | How |
| --- | --- |
| Command field | Type a command in the field showing `help()`. The output goes to the Console. |
| Script file | Open a `.py` or `.vtx` file like any other file, or call `vtx.runScript(path)`. |
| Command line | `vtx script.py` runs the script at startup. Add `--no-gui --no-graphics` to run it without a window. |

The `vtx` module is already imported. `help(vtx)` or `help(vtx.camera)` prints the documentation of any element.

## Quick start

```python
vtx.download("4hhb")
system = vtx.getSystem("4hhb")

chain = system.getChain(0)
chain.setRepresentation("Sticks")
chain.setSelected()
vtx.camera.orient(chain, duration=1000)

vtx.makeSnapshot(filename="hemoglobin")
```

## Conventions

- **Calls are synchronous.** Each call returns once VTX has applied it. `openFile` and `download` wait until the system is loaded; camera moves with a positive `duration` (in milliseconds) wait until the animation ends.
- **Objects are handles.** `System`, `Chain`, `Residue`, `Atom`, presets and viewpoints refer to VTX data; they do not copy it. Two handles to the same element compare equal and can be used as dictionary keys.
- **Indices start at 0.** Collections support `len`, iteration, negative indices and slices: `system.getAtoms()[10:20]`.
- **Index lists.** Functions taking indices accept a `RangeList`, a `Range`, a list or a tuple: `system.getResidues([0, 1, 5])`.
- **Errors raise Python exceptions.** `ValueError` for an invalid argument or a deleted element, `IndexError` for an index out of range.

## Reference

| Page | Content |
| --- | --- |
| [Functions](Python-API-Functions) | Module functions, `vtx.camera` and `vtx.selection` |
| [Systems and topology](Python-API-Systems) | Systems, chains, residues, atoms, bonds, categories and their collections |
| [Selection](Python-API-Selection) | Current selection |
| [Camera](Python-API-Camera) | Camera and viewpoints |
| [Trajectory](Python-API-Trajectory) | Trajectory playback and frames |
| [Presets and colors](Python-API-Presets) | Representation, color layout and graphics presets, color schemes |
| [Base types](Python-API-Types) | Vectors, quaternions, colors, ranges and bounding boxes |

The reference pages are generated from the VTX docstrings by `script/python_api_doc.py`. Do not edit them by hand: update the docstrings and run the script again.
