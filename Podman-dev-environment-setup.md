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

Make a new pod to handle networking. Note: this only needs to be done once!

`podman pod create --name palmcao_pod -p 40000-40500:40000-40500 -p 8080:8080`

Start palmtcs-sim on port 40500:

`podman run -d --rm --pod palmcao_pod --name palmtcs-sim -e "PORT=40500" palmtcs-sim`

Start palmtcs on port 40000:

`podman run -d --rm --pod palmcao_pod --name palmtcs -e "PORT=40000" -e "TCS_HOST=0.0.0.0" -e "TCS_PORT=40500" palmtcs`

Start palmcao UI on port 8080:

`podman run -d --rm --pod palmcao_pod --name palmcao -v ~/Dev/mux-org/palmcao/config/palmcao.yaml:/app/config.yaml palmcao`

**NOTE** AK to come up with a better config file here that only depends on TCS