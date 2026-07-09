# Python API

This section is a Work In Progress.
In the meantime, you can type 

```python
help()
```

in the python console to be guided through available commands and docstrings.

## Application

### `quit`

## Camera

### `setCameraPosition`

### `setCameraRotation`

### `setCameraFov`

### `setCameraNearClip`

### `setCameraFarClip`

### `setCameraProjectionOrthographic`

### `setCameraProjectionPerspective`

### `resetCamera`

### `orientCamera`

### `straightTravelCamera`

### `getCameraPosition`

### `getCameraRotation`

## Color

### `setColorScheme`

### `setColorSchemeSelected`

### `setSecondaryStructureColorScheme`

## Input and output

### `makeSnapshot`

### `openFile`

### `associateTrajectory`

### `download`

## Representation

### `setRepresentation`

### `setRepresentationSelected`

## Scene

### `newScene`

### `deleteSystem`

### `deleteSystemSelected`

### `setColorLayout`

### `setGraphicsConfig`

## Selection

### `selectAll`

### `clearSelection`

### `select`

### `getSelectionState`

## System

### `getSystemIdByName`

### `getSystemIdByPdb`

### `getSystemIdByFileName`

## Visibility

### `showAll`

### `hideAll`

### `setVisibleSelected`

### `setVisible`

### `getVisibleState(systemId, item=SYSTEM_ITEM.SYSTEM, index=None)`

Returns the visibility state of a system or one of its items.

#### Parameters

| Name | Type | Default | Description |
|---|---|---|---|
| `systemId` | `int` | required | Identifier of the system to inspect. |
| `item` | `SYSTEM_ITEM` | `SYSTEM_ITEM.SYSTEM` | Type of system item to inspect. |
| `index` | `int \| None` | `None` | Index of the item. It is not required when inspecting the whole system. |

#### Returns

| Type | Description |
|---|---|
| `VISIBLE_STATE` | Current visibility state of the requested system item. |
