# Tuning Log

| Run | Change tested | Best val RMSE | Notes |
|---|---|---|---|
| resnet18 | cnn transfer with resnet18 for 50 epochs | 5.47 | Initial run |
| resnet50 | resnet50 with 23.5M parameters | 6.13 | learned faster early but overfit (train MAE 3.2 vs val 5.2) |
| resnet18_step_lr_10 | Added adaptive learning rate with step learning | 11.215 | learning too quickly when learning rate dropped |
| resnet18_step_lr_30 | adjusted drop to 30 which is where the resnet18 run reached its best epoch | 6.17 | less noisy in last 20 epochs |