# Real-Time Snake Identification

AI-based real-time snake identification project for Sri Lankan snake species using deep learning, image preprocessing, and classification.

## About the Project
This project focuses on identifying Sri Lankan snake species from images using a deep learning-based pipeline. It is designed as a real-time identification system that can support faster and more accurate recognition in practical situations.

## Features
- Snake / non-snake validation
- Snake detection and localization
- Image preprocessing
- Species classification
- Confidence score output

## Project Structure
- `src/` - source code for preprocessing, training, evaluation, and prediction
- `models/` - saved trained models and class index file
- `screenshots/` - project screenshots and sample outputs

## Models Included
- `binary_best.keras` - binary classifier for snake / non-snake validation
- `species_best.keras` - species classification model
- `class_index.json` - class label mapping file

## Technologies Used
- Python
- TensorFlow / Keras
- Deep Learning
- Computer Vision
- Google Colab

## Objective
The main goal of this project is to build an intelligent snake identification system that can classify snake species from images more effectively.

## Note
The mobile application code is not included in this repository yet. It can be added in a future update.

## Future Improvements
- Add mobile application integration
- Improve real-world image preprocessing
- Improve accuracy for similar-looking snake species
- Add API deployment support
