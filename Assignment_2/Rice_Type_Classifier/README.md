# Rice Type Classifier

## Problem Statement
Implement ANN based solution for the Classification of Rice varieties (Arborio, Basmati, Ipsala, Jasmine and Karacadag). 
Submit complete report, working code and readme file.

### Dataset
Rice Image Dataset - Kaggle: [Rice Image Dataset](https://www.kaggle.com/datasets/muratkokludataset/rice-image-dataset) <br>
Total Images = 75K <br>
Rice Images per Class = 15K <br>
Image Size: 250 x 250<br>
Training Set: 0.8<br>
Testing Set: 0.2<br>
Rice Classes:
1. Arborio
2. Basmati
3. Jasmine
4. Ipsala
5. Karacadag


### Preprocessing
1. Image Resize: 28 x 28 (any bigger would make my kernels crash on both Kaggle and Colab due to memory limitations)
2. Normalization
3. One-hot encoding of Labels

### Model
The assignment asked to use an Artificial Neural Network. 
### ANN Details: 
1. Input Layer
2. 3 hidden layers (activation = relu)
3. Output Layer (activation = softmax)

Training Epochs: 20 <br>
![Training - Validation Accuracy Curve](rice_id_training_acc.png)

### Evaluation Metrics: 
1. Accuracy: 0.987
2. Confusion Matrix:<br>
![Confusion Matrix](rice_confmat.png)



---  




