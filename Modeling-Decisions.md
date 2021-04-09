The purpose of this wiki is to record modeling decisions made along the way of building our spike classifier model, so that we can go back and  adjust/justify them when tuning the model hyperparameters.

# Pre-Processing
- name of modeling decision/hyperparameter : choice made/value selected : justification
- Bandpass filter cutoffs : (300Hz, 3kHz) : obtained from Neural Implants and Interfaces HW4
- filter order : 1 : arbitrary
- filter type : butterworth : default
