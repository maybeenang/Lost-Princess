# Lost Princess

A 2D platformer game by **Dorblezeez Company**, built with **PyGame (Python 3)** and packaged to run **in Docker**, so it plays without installing Python or PyGame locally.

## Features

- 2D platformer gameplay with PyGame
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

See the screenshots in the repository and the in game instructions.

## Topics

`python3`, `pygame`, `docker`, `game`

## License

No license declared.
