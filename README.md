Multimodal Housing Price Prediction

Objective
The objective of this project is to predict housing prices using both structured tabular data and house images. This demonstrates multimodal machine learning by combining CNN-based image features with traditional regression features.

Datasets

Tabular Data:
California Housing Dataset  
https://www.kaggle.com/datasets/camnugent/california-housing-prices  

Image Dataset:
Houses Dataset  
https://www.kaggle.com/datasets/jessemostipak/houses-dataset  

Methodology

Tabular Data Processing
- Removed missing values
- One-hot encoded categorical features
- Standardized numerical features

Image Feature Extraction
- Used pretrained **MobileNetV2**
- Extracted feature embeddings (no CNN training)
- Reduced computational cost

Feature Fusion
- Combined:
  - Tabular features
  - Image embeddings
- Used numpy.hstack() to merge features

Regression Model
- Trained Linear Regression model
- Evaluated using:
  - MAE (Mean Absolute Error)
  - RMSE (Root Mean Squared Error)

Evaluation Metrics
- MAE
- RMSE

Key Results
- Successfully integrated multimodal inputs
- Pretrained CNN significantly reduced training cost
- Demonstrated feature fusion capability

Skills Demonstrated
- Multimodal Machine Learning
- CNN Feature Extraction
- Transfer Learning
- Regression Modeling
- Feature Engineering

Future Improvements
- Train custom CNN
- Use Deep Neural Network for final regression
- Add cross-validation
- Deploy as interactive web app
