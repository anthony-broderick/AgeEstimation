# Tuning Log

## How to run final solution
1. Run the notebook from the top to the second to last cell. This will run everything except for building the kaggle submission.
2. Cell 2 will ask for your kaggle username and api key. This can be found in the legacy key section of your profile in kaggle. I downloaded the json of it and used it to copy and paste the values in when prompted. The .gitignore will keep "kaggle.json" out if named exactly that.
3. The final cell can be run to build a kaggle submission csv, following the structure of the one mentioned in the competition. 

## Runs
| Run | Change tested | Best val RMSE | Notes |
|---|---|---|---|
| resnet18 | cnn transfer with resnet18 for 50 epochs | 5.47 | Initial run |
| resnet50 | resnet50 with 23.5M parameters | 6.13 | learned faster early but overfit (train MAE 3.2 vs val 5.2) |
| resnet18_step_lr_10 | Added adaptive learning rate with step learning | 11.215 | learning rate dropped too early |
| resnet18_step_lr_30 | adjusted drop to 30 which is where the resnet18 run reached its best epoch | 6.17 | less noisy in last 20 epochs |
| resnet18_5kfold | used 5 k-fold cross validation | last ten avg: 6.24 ± 0.55 | folds 1 and 4 looked to still be improving by the final epochs |
| resnet18_5kfold_augmentationsV1 | augmentation changes: crop 0.9–1.0, jitter 0.1, sat 0.1, hue 0.1, rotation 5 degrees | 6.41 ± 0.81 | slightly worse than 6.24, reverted to original augmentations |
| resnet18_5kfold_75epochs | increasing epochs from 50 to 75 | 6.54 ± 0.49 | plateu around 35 epochs, keeping 50 |
| dinov2_ViT_transfer_5kfold | switching to ViT transfer with dinoV2 | 7.01 ± 0.68 | still seemed to be learning by final epochs |
| dinov2_ViT_transfer_5kfold_headLR | switched to differential lr (backbone 3e-5, head 1e-4) | 6.20 ± 0.46 | fixed slow start but seems to overfit now around 20-30 epochs |
| dinov2_ViT_transfer_5kfold_cosine | warmup/cosine, weight decay 0.05 | 5.83 ± 0.57 | best epoch vs last 10 epoch only had a difference of 0.1, still overfitting though |
| clip_l14_ridge | frozen CLIP ViT-L/14 features and RidgeCV | 5.79 ± 0.69 | best k-fold with the highest error ages 60+ |
| clip_h14_laion2b_ridge | switched to CLIP ViT-H/14, laion2b + RidgeCV | 5.30 ± 0.36 | new best predictions.  |


## Steps I took
- My first approach was to try cnn transfer with the resnet18 model, which provided a strong initial run. This provided me with a score of 6.32 on my kaggle submission.
- Then, I tried with resnet50, having worse results. It learned faster but overfit early.
- Next, I added a stepped learning rate, going back to resnet18. This provided a much worse result as it learned too quickly when the learning rate dropped.
- I wanted to try a different value for the stepped learning rate, so I switched to 30, which achieved much better results, yet still worse than my very first run.
- Then, I wanted to add 5k-fold cross validation to see if my initial runs were getting lucky or unlucky with the split. It happened to be the case that the first and fourth folds tend to perform best. I continued to use 5k-fold cross validation for the rest of my runs.
- Until this point, I didn't touch augmentations much, so I tried adding crop, jitter, saturation, hue, and rotation. The idea was that the crop, so long as it didn't crop the main features of the face, could provide improved results, and the color augmentations could simulate verying skin tones and image brightness environments. The rotation was a tiny augmentation in case images were generated with a slight head tilt. These augmentations performed slightly worse, and all but the rotation was discarded.
- Next, I added 25 more epochs since folds 1 and 4 looked like they still had some room to improve, however, most folds plateud around 35 epochs. I reverted it back to 50 epochs.
- I then tried switching to ViT with the DINOv2 model to see if it could better recognize features such as wrinkles and discolorations in skin. This approach had worse results, but seemed to still be learning by the final epochs.
- Because of this, I switched to a differential learning rate in which I set the backbone lr to 3e-5 and the head lr to 1e-4. This accelerated the learning rate at the beginning but still had overfitting around the halfway mark for the epochs.
- I then switched the step learning rate to a cosine learning rate, also adding a warmup and adjusting the weight decay to 0.05. The goal of this was to smooth out the learning rate so that it didn't begin overfitting so early. This provided much better results, which I submitted to kaggle. However, the score on the submission was a 6.34, .02 points higher than my first submission. This could change once the rest of the data set is released but still worth improving.
- It seemed as though I plateued with these models and that augmentations and hypertuning parameters would only improve my score by tenths. I researched pretrained models that work better for ai-generated images and found OpenAI's CLIP model. It was suggested to use RidgeCV for validation, so I implemented that using scikit as well. This generated the best results since starting cross fold validation, and I was able to add an additional print to see what ages the model was performing worse on. With that, I got the following values below.

    clip_114_ridge prediction mean errors
    ages   0- 20: mean error  +1.65
    ages  20- 40: mean error  +0.16
    ages  40- 60: mean error  +0.58
    ages  60- 80: mean error  +3.01
    ages  80-110: mean error  -3.48

    Furthermore, printing out the images of the ages 60-110 with the predictions showed that some of the images in the 60-80 range looked just as old as the images in the 80-110 range. This may suggest that some luck may be involved with improving the guesses in the higher age ranges. 

- In the same github that I found the openAI CLIP model for my last run, it mentioned a larger model, laion2b that I wanted to try to see if having trained on a much larger dataset could diminish the error for the larger ages. It provided a much better result of 5.30 ± 0.36, which is nearly .5 lower with a smaller variance. Each age bucket performed slightly better across the board, with similar over/underpredictions apart from the ages 20-40 bucket, which very slightly underpredicted the age.

    ages   0- 20: mean error  +1.28
    ages  20- 40: mean error  -0.04
    ages  40- 60: mean error  +0.53
    ages  60- 80: mean error  +2.76
    ages  80-110: mean error  -3.01

## Final Submission
Model: OpenCLIP ViT-H/14 (LAION-2B) with frozen features and ridge regression
RMSE 5.30 ± 0.36

## Helpful Links
Learning rate methods
https://lalatenduswain.medium.com/fine-tuning-pre-trained-models-the-right-way-a-step-by-step-guide-to-learning-rate-strategy-b3d9c0307222

CLIP for ai-generated images
https://github.com/openai/CLIP

https://github.com/yjtlab/awesome-aigc-image-detection

https://arxiv.org/abs/2312.00195

Scikit functions
https://scikit-learn.org/1.7/modules/generated/sklearn.linear_model.RidgeCV.html

https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.cross_val_predict.html