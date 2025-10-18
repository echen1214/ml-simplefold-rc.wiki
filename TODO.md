- [ ] train/test the other proteins

- [ ] train/test for the other labels
  - beta_b doesn't really have much data, it's almost like trying to do a zero shot
  - the others have different labels
  - feels like there's not that much to learn working with the other proteins at first, plenty to learn from alpha a

- [ ] read through the compiled abstracts for ideas on hyperparameters

- [x] common config for slurm, lightning platform, ray platform

- local osx training possible? 

- hyperparameter search

- different model architectures
  - concat PLM embedding with SimpleFold atom embedding
  - LoRA fine-tune ESM model
  - Dan was interested in throwing a transformer on top of it 

- other featurization strategies ($\Delta E = E^{WT} - E^{Mut}$)
 
- change the splitting strategy to work around overfitting (share results with Chris)

- optimizing GPU usage during training

- adapt train.py to allow resuming training from checkpoint