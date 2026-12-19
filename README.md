# Image processing and filtering

[Open the notebook](filters.ipynb) to explore color segmentation, noise removal and resampling with NumPy, SciPy and Matplotlib.

## Run locally

~~~sh
python -m pip install -r requirements.txt
jupyter lab filters.ipynb
~~~

Choose **Run All Cells**. Each missing input gets a synthetic example generated in memory. The green disk and red octagon stand in for the apple and stop sign. The brightness experiment uses a color gradient. No external image download is required.

## Experiments

- Compare channel thresholds with a manual RGB-to-HSV conversion and fill holes in the resulting masks.
- Inspect the Fourier spectrum and remove periodic vertical stripes. The paired rejection bands are centered 43 bins from the origin to match the synthetic signal. Adjust this offset for other images.
- Compare average, Gaussian and median filtering, then inspect the effect of smoothing before reducing an image to 40 by 40 pixels.

To substitute your own inputs, place 8-bit RGB files named `colors.png`, `apple.jpg`, `stop-sign.jpg` and `dog.jpg` in an `Images` folder next to the notebook. The noise and smoothing experiments accept grayscale `bandnoise.png` and `cameraman.jpeg`.
