# Tuning Log

| Run | Change tested | Best val RMSE | Notes |
|---|---|---|---|
| resnet18 | cnn transfer with resnet18 for 50 epochs | 5.47 | Initial run |
| resnet50 | resnet50 with 23.5M parameters | 6.13 | learned faster early but overfit (train MAE 3.2 vs val 5.2) |
| resnet18_step_lr_10 | Added adaptive learning rate with step learning | 11.215 | learning too quickly when learning rate dropped |
| resnet18_step_lr_30 | adjusted drop to 30 which is where the resnet18 run reached its best epoch | 6.17 | less noisy in last 20 epochs |
| resnet18_5kfold | used 5 k-fold cross validation | Best-epoch:   5.72 ± 0.48; Last-10 avg:  6.24 ± 0.55 | folds 1 and 4 looked to still be improving by the final epochs |
| resnet18_5kfold_augmentationsV1 | augmentation changes: crop 0.9–1.0, jitter 0.1, sat 0.1, hue 0.1, rotation 5 degrees | 6.41 ± 0.81 | slightly worse than 6.24 |