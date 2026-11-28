# Lost Princess

**Lost Princess** by Dorblezeez Company: a PyGame platformer game packaged to run **in Docker**, so it can be played without installing Python or PyGame locally. The existing README is already detailed with images; this PR adds a normalized English structure on top of it.

## Features

- 2D game built with PyGame (Python 3)
- Runs in a Docker container with audio and display passthrough
- Game assets in `Assets/Docs/`

## Prerequisites

- Docker (with X11 forwarding on Linux)

## Running

Build and run with display forwarding:

```bash
docker build -t lost-princess .
docker run -it --rm \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  lost-princess
```

On macOS/Windows an X server (XQuartz / VcXsrv) is required for display forwarding.

## Gameplay

See the screenshots in the existing README and the in game instructions.

## Topics

`python3`, `pygame`, `docker`, `game`

## License

No license declared.

---

*Note: the existing README is already high quality; merge only if the normalized structure is preferred.*
