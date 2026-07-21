# MLP Handwriting Analyzer

A project that implements a Multilayer Perceptron (MLP) neural network from scratch (using NumPy/SciPy) to recognize and analyze handwritten input, served through a Flask web application.

## Overview

This project pairs a hand-built MLP classifier with a lightweight web interface: users interact with the app in the browser (HTML/CSS/JavaScript front end), and a Flask backend runs the trained model to classify handwriting samples in real time. The model's training data originates from EMNIST dataset of hand-drawn letters, stored under `data/matlab`.

## Tech Stack

- **Python** — core MLP implementation and Flask backend
- **JavaScript / HTML / CSS** — browser-based front end for submitting/drawing handwriting input
- **NumPy / SciPy** — numerical computation for the neural network (forward/backward propagation)
- **Matplotlib** — visualization (e.g., training curves, sample digits)
- **Flask + Flask-CORS** — web server and API
- **Gunicorn** — production WSGI server

## Website

The website link is: https://handwriting-analyzer-e146.onrender.com. It might take a second for the website to spin up, but once it has loaded you can select one of the pre-trained models and then draw a letter and click guess to have it analyzed.

## Model Performance

For analyzing letters our best models achieved \~85% accuracy on the testing data, with some letters faring better than others. Per-letter accuracy for one of the models is shown below:
 
| Letter | Accuracy | Letter | Accuracy | Letter | Accuracy |
|:------:|:--------:|:------:|:--------:|:------:|:--------:|
| A | 77.46% | J | 86.08% | S | 93.59% |
| B | 88.71% | K | 79.73% | T | 92.05% |
| C | 80.00% | L | 58.46% | U | 89.53% |
| D | 84.29% | M | 90.32% | V | 86.11% |
| E | 88.73% | N | 80.95% | W | 88.75% |
| F | 91.89% | O | 96.74% | X | 90.54% |
| G | 58.62% | P | 90.91% | Y | 90.79% |
| H | 72.73% | Q | 85.92% | Z | 89.61% |
| I | 85.71% | R | 82.50% | | |
 
**Overall accuracy: 84.65%**
 
Accuracy varies notably by letter — `O` (96.74%), `S` (93.59%), and `F` (91.89%) perform best, while `L` (58.46%) and `G` (58.62%) are the most frequently misclassified, likely due to visual similarity with other letters (e.g., `L`/`I`, `G`/`Q`/`C`).

## How It Works

1. A user provides a handwriting sample through the web interface (e.g., drawing on a canvas or uploading an image).
2. The input is preprocessed and fed into the trained MLP model stored in `models/`.
3. The MLP, implemented with NumPy/SciPy, performs a forward pass and returns a prediction.
4. Results are sent back to the front end and displayed to the user.

## Acknowledgments

Built as an AP Computer Science passion project in the span of 2 weeks exploring neural networks and full-stack deployment of a machine learning model, with the help of [Aristotle Angeletos](https://github.com/AristotleTheThinker/).
