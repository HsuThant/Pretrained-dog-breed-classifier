# Pretrained-dog-breed-classifier

# Using a Pre-trained Image Classifier to Identify Dog Breeds

A Python project from Udacity that uses pre-trained Convolutional Neural Network (CNN) architectures (**AlexNet**, **VGG**, and **ResNet**) via ImageNet to classify images for a citywide dog show registration system.

## Project Overview

Participants registering for the dog show submit a photo along with their pet's biographical information. This tool automates verification by:
1. Checking whether a submitted image actually shows a **dog** or **not a dog**.
2. Evaluating how accurately each CNN architecture identifies the **dog's breed**.
3. Timing how long each architecture takes to run to compare **accuracy vs. runtime**.

## Key Features & Tasks

- **Image Label Extraction:** Parses true dog breed labels from image filenames.
- **Pre-trained Model Evaluation:** Runs `classifier.py` with three CNN architectures: `alexnet`, `vgg`, and `resnet`.
- **Accuracy Comparison:** Measures the percentage of correctly classified dogs, non-dogs, and specific dog breeds (including visually similar breeds like *Great Pyrenees / Kuvasz*, *German Shepherd / Malinois*, and *Beagle / Walker Hound*).
- **Performance Timing:** Records total runtime to analyze the trade-off between speed and accuracy.

## How to Run

1. Make sure you have **Python 3** and **PyTorch / torchvision** (plus **Pillow**) installed.
2. Run the classification script from the project folder:
   ```bash
   python check_images.py --dir pet_images/ --arch vgg --dogfile dognames.txt
