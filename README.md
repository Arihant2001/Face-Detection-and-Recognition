# Face Detection and Recognition

A MATLAB-based computer vision project that combines Viola-Jones face detection with AlexNet transfer learning to detect faces through a webcam and identify registered users.

The accompanying IEEE-style research paper documents the algorithms, system architecture, and implementation approach.

## Features

- Real-time webcam face detection
- Viola-Jones face localization using `vision.CascadeObjectDetector`
- Face cropping and resizing to 227 × 227 pixels
- AlexNet-based transfer learning
- Registered-user classification
- Webcam-based dataset collection
- Separate sigmoid/SGD neural-network demonstration
- Included research paper

## How It Works

1. `image_data_collection.m` captures webcam frames and crops detected faces.
2. Captured images are resized and organized by person.
3. `train_model.m` replaces the final AlexNet classification layers and trains the network on the custom dataset.
4. `testing.m` detects a face in the live webcam feed and passes it to the trained network.
5. The first detected face is classified using the generated MATLAB network.

## Project Structure

```text
Codes/
├── image_data_collection.m
├── train_model.m
├── testing.m
├── training.m
├── SGD_method.m
├── Sigmoid.m
├── Testing1.m
└── Trained_nn.mat

```

- `image_data_collection.m` collects face samples from a webcam.
- `train_model.m` performs AlexNet transfer learning.
- `testing.m` runs real-time recognition.
- `training.m`, `SGD_method.m`, `Sigmoid.m`, and `Testing1.m` demonstrate a separate SGD-based neural-network example.
- `Trained_nn.mat` contains weights for the small SGD demonstration, not a trained face-recognition model.

## Requirements

- MATLAB
- Image Processing Toolbox
- Computer Vision Toolbox
- Deep Learning Toolbox
- Deep Learning Toolbox Model for AlexNet Network
- MATLAB Support Package for USB Webcams
- A webcam

The repository does not specify an exact MATLAB release. Use a MATLAB release that supports pretrained AlexNet models and verify the required toolboxes in MATLAB Add-On Explorer.

## Dataset Setup

The repository does not include an image dataset or trained AlexNet model.

Create a dataset in `Codes/dataset` using this structure:

```text
Codes/dataset/
├── Person_A/
│   ├── 001.bmp
│   ├── 002.bmp
│   └── ...
└── Person_B/
    ├── 001.bmp
    ├── 002.bmp
    └── ...
```

Folder names become the person labels because `train_model.m` uses:

```matlab
allImages = imageDatastore('dataset', ...
    'IncludeSubfolders', true, ...
    'LabelSource', 'foldernames');
```

Use varied images with different facial angles and lighting conditions for better performance.

## Running the Project

1. Clone the repository and open MATLAB.
2. Set `Codes` as the current MATLAB folder or add it to the MATLAB path.
3. Install the required toolboxes and webcam support package.
4. Create the labeled dataset described above.
5. Train the recognition network:

```matlab
train_model
```

This generates `mytrainingNet.mat`, which is not included in the repository.

6. Run live recognition:

```matlab
testing
```

Close the MATLAB figure or interrupt the script to stop the webcam feed.

## Additional SGD Example

```matlab
training
Testing1
```

This example demonstrates a sigmoid-output neural network trained with SGD. It is an XOR-style educational example and is not part of the face-recognition pipeline.

## Limitations

- Recognition quality depends on dataset size and diversity.
- Webcam support is platform-dependent.

## Suggested Improvements

- Add face embeddings and similarity-based identification.
- Support multiple faces in each frame.
- Add unknown-person rejection.
- Automate dataset registration and validation.
- Report accuracy, precision, recall, and confusion matrices.
- Add modern pretrained architectures and reproducible environment setup.
- Package the project with a sample dataset or pretrained model.
