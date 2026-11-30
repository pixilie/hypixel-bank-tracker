# Hypixel Bank Tracker

> **Note:** this repository lives on [Tangled](https://tangled.org/pixilie.net/hypixel-bank-tracker), GitHub is only a mirror. If you came here from GitHub to open a pull request, it would be even better to open it on [Tangled](https://tangled.org/pixilie.net/hypixel-bank-tracker) if you can.

# Configuration

The following environment variable are read.

- `HBT_HYPIXEL_API_KEY`: an hypixel API key found at https://developer.hypixel.net/

- `HBT_PROFILE_UUID`: the uuid of a skyblock coop profile

- `HBT_PORT`: the port on which the HTTP server is

  note: the server only binds to `127.0.0.1`, use a reverse proxy to expose the service

- `HBT_TIME_OFFSET`: offset (in hours) to apply to timestamps compared to machine time

- `HBT_STATIC_FOLDER`: the folder where all the static files are expected
