The model is build upon the Forest Diffusion Model (https://pypi.org/project/ForestDiffusion/) for seismic dataset.
# DATASET
We have released a synthetically generated earthquake dataset to support researchers in developing and training earthquake early warning (EEW) models for India and other regions with similar geological characteristics. This repo hopes to provide extra dataset and framework to fill gaps in the data scare region of the world for EEW systems.

# StaFF-Diff diffusion
StaFF-diffusion with stacked ensemble model and flow matching for Indian dataset


Diffusion
Input: 15 earthquake parameters are passed as input per record.

The model is trained using these parameters.

Sampling: The 10000 new records parameters are generated from the trained diffusion model.
