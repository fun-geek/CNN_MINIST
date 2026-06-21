# CNN Handwritten Digit Classification using TensorFlow

## Aim
To implement a Convolutional Neural Network (CNN) using TensorFlow/Keras for handwritten digit classification on the MNIST dataset.

## Dataset
MNIST Dataset

- 60,000 training images
- 10,000 testing images
- Image size: 28 x 28 pixels
- Classes: 0,1,2,3,4,5,6,7,8,9

## Requirements

- Python 3.x
- TensorFlow
- Matplotlib

Install dependencies:

pip install tensorflow matplotlib

## CNN Architecture

Input Layer (28x28x1)
        ↓
Conv2D (32 filters, 3x3)
        ↓
ReLU Activation
        ↓
MaxPooling2D (2x2)
        ↓
Flatten
        ↓
Dense (128 neurons)
        ↓
Dense (10 neurons, Softmax)
        ↓
Output (Digit 0-9)

## Steps

1. Import libraries
2. Load MNIST dataset
3. Normalize pixel values
4. Reshape images
5. Build CNN model
6. Compile model
7. Train model
8. Evaluate model
9. Predict digit

## Training

Epochs: 5

Optimizer: Adam

Loss Function:
sparse_categorical_crossentropy

Metric:
Accuracy

## Results

Test Accuracy: Approximately 98%

## Output

The model predicts handwritten digits from 0 to 9.

Example:

Actual Digit: 7
Predicted Digit: 7

## Conclusion

A CNN model was successfully implemented using TensorFlow/Keras and achieved high accuracy in handwritten digit recognition on the MNIST dataset.