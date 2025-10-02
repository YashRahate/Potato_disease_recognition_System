# Potato Disease Recognition System

A machine learning / deep learning based system to detect diseases in potato leaves from images. Given an image of a potato leaf, the system classifies whether it is healthy or affected by a specific disease (e.g. Late Blight, Early Blight, etc.).

## Features

- Classifies multiple potato leaf diseases (and healthy)  
- Uses convolutional neural networks (CNN) / transfer learning  
- Web / GUI interface to upload an image and get the prediction  
- Training notebook included, along with checkpoints  
- Lightweight model suitable for deployment (e.g. on edge devices)  

## Screenshot

*Example of uploading leaf image and getting prediction*  

![alt text](image.png)

*(You should replace the above with your actual screenshot)*

## Installation

See [Installation Guide](docs/INSTALLATION.md) for detailed setup instructions.

## Usage

After setup, you can run:

```bash
python main.py --image_path path/to/leaf.jpg
