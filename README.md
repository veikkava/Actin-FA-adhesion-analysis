# Actin-FA-adhesion-analysis
Actin dynamics and FA adhesion analysis pipeline on cellprofiler for paper "microRNA-135a-5p fine-tunes actin dynamics and focal adhesions". Journal of Cell Science

Cellprofiler version 4.28


Supplementary File 1:
After rescaling the intensities to use the full intensity scale cells were segmented using the GFP channel. Actin filaments were then identified by enhancing linear texture features and subsequently segmented. Edge-localised actin was defined as filament area within 7 pixels of the cell border, whereas cytosolic actin was defined as filament area more than 7 pixels from the cell border. Basic morphological and intensity features were then calculated and exported based on the cell and actin masks for downstream statistical analysis. 

Supplementary File 3 
Per-image intensity percentiles (98th–99th) were measured and used to normalize each channel with intensity rescaling operations to reduce inter-image variability. Edge-enhancement and Gaussian smoothing filters were applied to the GFP channel before segmenting the boundaries of transfection-positive cells. GFP-positive cells in each field were then filtered based on GFP intensity and distance from the image borders to retain well-focused cells. Filamentous structures were enhanced on the actin channel prior to segmentation, and speckled structures were similarly enhanced on the vinculin channel to segment focal adhesions from the background. Edge-localized focal adhesions and actin were defined as structures within 9 pixels of the inner border of the cell mask. Intensity and basic morphological features were calculated on the cell, focal adhesion and actin masks and exported for downstream statistical analysis. 
