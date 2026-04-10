# AI-Powered Thrift Clothing Classifier (YOLOv8)

An image classification system that automatically categorizes clothing items (T-shirt, Dress, Pants, etc.) using YOLOv8.

## Model Details

- Model: YOLOv8 (Ultralytics)
- Task: Image Classification
- Classes:
  - T-Shirt
  - Pants
  - Dress
- Training Environment: Google Colab
- Framework: Python, PyTorch

  ## Dataset

- Custom dataset of clothing images
- 3 categories
- Images labeled and structured for YOLOv8 classification
- Image divided into training and validation sets

  ## Results

- Achieved accurate classification on test images
- Example predictions: <img width="1561" height="801" alt="mlresult" src="https://github.com/user-attachments/assets/502bddf1-aad2-48e3-a09c-f494887ec7ad" />

 ## Limitations

While the model achieves good performance on standard test images, it shows reduced accuracy on real-world scenarios involving:
- Complex backgrounds
- Multiple objects within a single frame
- Occlusions or partially visible items

These limitations highlight the need for more diverse training data and potential use of object detection instead of classification for improved robustness.

## Future Improvements

- Increase dataset size for better accuracy
- Add multi-label classification
- Deploy as an API
- Integrate real-time predictions in web app

  ## Author

Juniper Poudyal  
Computer Engineering Student   
