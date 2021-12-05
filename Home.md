Welcome to the PlatformerCamera wiki!


# Camera initialisation
## camera_init
Creates and initialises a new camera with the provided resolution.
Default size uses the width and height from the **global.Game** struct.
| Parameter | Description       |
|-----------|-------------------|
| width     | Resolution width  |
| height    | Resolution height |

**Returns:**

```Camera struct```

# Basic camera settings
## camera_set_lock
Blocks the camera's movement to a defined region.

**Notes:**
* Leave a var blank to keep the current setting.
* Locking is removed whena value less than zero is entered.
* Camera's by default have no locking when initialised.

| Parameter | Description                         |
|---------------|-----------------------------------------|
| camera        | Camera struct returned from camera_init |
| left          | Left boarder                            |
| top           | Top boarder                             |
| right         | Right boarder                           |
| bottom        | Bottom boarder                          |


## camera_set_zoom
Changes the zoom scale of a camera, but will not change it's resolution.
| Parameter | Description                         |
|---------------|-----------------------------------------|
| camera        | Camera struct returned from camera_init (Default: 1.0) |
| zoom          | Zoom amount as a float|
