## Instructions for building a basic dev environment:

1. Install podman and configure a new podman machine (if on Windows or MacOS)
2. Clone the palmtcs, palmtcs-sim, tcspy, and palmcao repositories
3. Build each container using make. Inside each repository directory:

`make prod`

Note that for building the palmtcs container, you also need to provide the location of the tcspy library:

`make prod TCSPY=/path/to/tcspy`

If make is not available, use the following commands to build each container:

**palmtcs**: 

`podman build -f Dockerfile -t palmtcs --build-context tcspy=/path/to/tcspy --platform linux/amd64 --no-cache .`

**palmtcs-sim**: 

`podman build -f Dockerfile -t palmtcs-sim --platform linux/amd64 --no-cache .`

**palmcao**: 
Inside the palmcao/client directory:

`podman build -f Dockerfile -t palmcao --platform linux/amd64 --no-cache .`

## Instructions for starting the basic dev environment: