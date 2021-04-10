The purpose of this wiki is to record modeling decisions made along the way of building our spike classifier model, so that we can go back and  adjust/justify them when tuning the model hyperparameters.

# Format 
- name of modeling decision/hyperparameter : choice made/value selected : justification

# Pre-Processing
- Bandpass filter cutoffs : (300Hz, 3kHz) : obtained from Neural Implants and Interfaces HW4 (NII-HW4)
- Lowpass filter cufoff : 100Hz : LPF cutoffs are in range (100Hz, 300Hz)
    - https://arxiv.org/pdf/1206.0560.pdf#:~:text=The%20Local%20Field%20Potential%20(LFP,potential%20recorded%20with%20intracranial%20electrodes
- lowpass downsampling rate : 1250Hz : hc3 dataset
- filter order : 1 : arbitrary
- filter type : butterworth : default
- thresholding method : non-linear energy operator (NEO) : NII-HW4 -- also not using neo leads to problems (inverted spike alignment, poor thresholding, etc.)
- threshold factor : 100 : it looks good
- spike width (number of samples) : 1 : to avoid double-counting spikes (it looks good)
- spike window : +- 1ms : Autoencoder paper uses (-1ms, +1.5ms) --> equal distance for convenience
- alignment point : maximum slope : autoencoder paper uses voltage maximum, but that yields some unsatisfactory alignments
- normalization : divide by max of absolute voltage for each channel : moves to range (-1, 1) (AE paper uses min-max normalization to (0, 1) range
- quite a few channels are dead (no voltage recording at all), will have to figure out how to deal with them (mandatory drop-out? lol)
- sometimes spikes are detected within 1ms of the end of the trial --> just throw away that spike