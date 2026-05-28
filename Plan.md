
# End goal
We want to have a podman container with a REST API that does a few things:
1. request images from the acquisition camera
2. process those images to determine a pointing error
3. send a command to TCS to fix the pointing error


# Discrete chunks of work to be done

## Infrastructure setup (build the container, etc.)
* just need to deal with this, can wait until later

## REST API (pretty easy, can wait)
Need endpoints for:
* triggering this whole thing
* calibration
   * ra/dec
   * cass ring angle - complication for later

## AutAq python script to actually do this - spend most of our time here
1. request images from the acquisition camera
2. process those images to determine a pointing error
3. send a command to TCS to fix the pointing error

### Data simulation

#### Must simulate
* fpa size (nrows x ncols)
* fpa pixel binning
* different sized "stars" -> simulates different amounts of turbulence
* random motion of star
* how many frames to produce
* stars with different brightness
* star moving around from frame to frame
* blobs as gaussian (https://andykee.github.io/prtools/generated/prtools.gauss.html)

#### Things that will add reality to the simulation
* optical propagation through turbulent phase screen
* trying to predict realistic radiometry

