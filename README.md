# Agricultural Field Boundary Segmentation in Finland and Slovenia

This project investigates why the same model detects fields more accurately in Finland than in Slovenia. It uses Sentinel-2 images from [Fields of The World (FTW)](https://source.coop/kerner-lab/fields-of-the-world) and tests how fine-tuning on Slovenian data affects both countries.

## Notebooks

### [01. Data exploration and preparation](notebooks/01_data_exploration.ipynb)

This notebook prepares the data for both countries.  
It also checks how the satellite images line up with the field labels.

- Downloaded 5,665 Finnish and 2,177 Slovenian image chips using the original data splits.
- Checked for missing metadata and duplicate chip IDs, then verified all 82 ZIP archives.
- Compared two Sentinel-2 images with three reference masks on a Slovenian sample.
- Estimated pixel dimensions in metres, calculated field areas and flagged fields touching image edges.

### [02. Pretrained model inference](notebooks/02_model_inference.ipynb)

This notebook runs a pretrained [FTW U-Net](https://github.com/fieldsoftheworld/ftw-baselines) with an EfficientNet-B3 encoder.  
It checks how well the model separates field interiors, boundaries and background.

- Tested both image orders on 550 Finnish and 216 Slovenian validation chips.
- Selected Window B followed by Window A because it improved field interior IoU in both countries.
- Saved prediction masks and used confusion matrices to identify common errors.

### [03. Field evaluation and error analysis](notebooks/03_evaluation_analysis.ipynb)

This notebook investigates the performance gap on the validation sets.  
It tests whether the same boundary error affects some field shapes more than others.

- Matched predictions to individual fields using instance IDs and intersection over union (IoU).
- Assigned zero IoU to missed fields and measured boundary distances in both directions.
- Compared ten characteristics using standardised mean differences and Spearman correlations.
- Reweighted five characteristics separately and tested five to nine groups.
- Compared fields of similar width or perimeter-to-area ratio (P/A) within the same image.
- Simulated a 7.13 m inward boundary shift fitted on Finnish fields. In Slovenia, simulated mean IoU was 0.2443, compared with 0.2576 for the model. Both values exclude fields touching image edges.

### [04. Fine-tuning on Slovenia](notebooks/04_finetuning.ipynb)

This notebook adapts the pretrained model to Slovenian fields.  
It selects the best checkpoint using field-level F1 on the Slovenian validation set.

- Trained on 1,733 chips for 30 epochs with a batch size of 16.
- Applied random rotations, horizontal flips and small brightness changes.
- Used AdamW with a lower learning rate for the encoder than for the decoder and segmentation head.
- Combined weighted cross-entropy and Dice loss, with class weights based on training data.

### [05. Impact of fine-tuning](notebooks/05_finetuning_impact.ipynb)

This notebook compares both models on independent test sets.  
It checks whether improvements in Slovenia carry over to Finland.

- Evaluated 588 Finnish and 228 Slovenian test chips.
- Compared field IoU, precision, recall, F1, missed fields and boundary distances.
- Estimated 95% confidence intervals using 10,000 paired bootstrap samples of image chips.
- Inspected predictions and compared results across the eight P/A groups from Notebook 03.
- Tested the effect of restoring the original encoder Batch Normalization statistics on both validation sets.


