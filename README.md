ASD & Olfactory Neuroimaging Pipeline

Computational neuroimaging workflows and Jupyter Notebooks developed as part of my doctoral research training in the Human Neuroimaging and Olfaction Laboratory at the National Brain Research Centre (NBRC).
Note: Scripts in this repository are adapted from hands-on training exercises (IBRO Neuroimaging School 2026) and validated on BIDS-structured training datasets. No raw participant MRI files are hosted in this repository.

Current Contents

• 00_ibro_multimodal_mri_training.ipynb — Multi-modal MRI inspection and feature extraction workflow adapted from IBRO Neuroimaging School (2026) training:
	• Structural MRI (T1w): NIfTI header/dimension inspection (nibabel) and FreeSurfer aparc+aseg cortical/subcortical parcellation overlay (nilearn).
	• Resting-State fMRI (rs-fMRI): 4D BOLD time-series slicing, 6-parameter head-motion visualization, and Posterior Cingulate Cortex (PCC) seed-based functional connectivity (NiftiSpheresMasker).
	• Diffusion MRI (dMRI): Multi-shell gradient filtering (b < 1500) and Diffusion Tensor Imaging (DTI) Fractional Anisotropy (FA) white-matter mapping (dipy).

Core Tools & Libraries

• Neuroimaging & Visualization: nibabel, nilearn, dipy, MRIcroGL, FSL, MRtrix3
• Data Analysis & Plotting: Python, numpy, matplotlib
