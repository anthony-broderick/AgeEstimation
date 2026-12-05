# Tuning Log

| Run | Change tested | Best val RMSE | Notes |
|---|---|---|---|
| resnet18 | cnn transfer with resnet18 for 50 epochs | 5.47 | Initial run |
| resnet50 | resnet50 with 23.5M parameters | 6.13 | learned faster early but overfit (train MAE 3.2 vs val 5.2) |
| resnet18_step_lr_10 | Added adaptive learning rate with step learning | 11.215 | learning too quickly when learning rate dropped |
| resnet18_step_lr_30 | adjusted drop to 30 which is where the resnet18 run reached its best epoch | 6.17 | less noisy in last 20 epochs |
| resnet18_5kfold | used 5 k-fold cross validation | last ten avg: 6.24 ± 0.55 | folds 1 and 4 looked to still be improving by the final epochs |
| resnet18_5kfold_augmentationsV1 | augmentation changes: crop 0.9–1.0, jitter 0.1, sat 0.1, hue 0.1, rotation 5 degrees | 6.41 ± 0.81 | slightly worse than 6.24 |
| resnet18_5kfold_75epochs | increasing epochs from 50 to 75 | 6.54 ± 0.49 | plateu around 35 epochs, keeping 50 |
| dinov2_ViT_transfer_5kfold | switching to ViT transfer with dinoV2 | 7.01 ± 0.68 | still seemed to be learning by final epochs |
| dinov2_ViT_transfer_5kfold_headLR | switched to differential lr (backbone 3e-5, head 1e-4) | 6.20 ± 0.46 | fixed slow start but seems to overfit now around 20-30 epochs |
| dinov2_ViT_transfer_5kfold_cosine | warmup/cosine, weight decay 0.05 | 5.96 ± 0.60 | best epoch vs last 10 epoch only had a difference of 0.1, still overfitting though |


https://lalatenduswain.medium.com/fine-tuning-pre-trained-models-the-right-way-a-step-by-step-guide-to-learning-rate-strategy-b3d9c0307222