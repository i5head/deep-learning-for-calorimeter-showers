# Deep Learning for Calorimeter Showers

How can a particle detector tell a single photon from two nearby photons? This project uses deep learning to answer that question with simulated energy deposits in an electromagnetic calorimeter. It also explores what a model can learn from single photon showers alone.

Developed for **PHY466 Introduction to Applied Deep Learning** at the University of Zurich. The project uses **Python, TensorFlow, and Keras**.

## What the models do

| Task | Approach | Evaluation |
| --- | --- | --- |
| Classification | Train on showers initiated by single photons and on events where a neutral pion decays into two photons. | Measure ROC AUC overall and across incoming particle energies. |
| Anomaly detection | Learn what typical photon showers look like using photon data only, then score how unusual each event is. | Compare its ROC curve with the classifier on the same held out events, including below and above 50 GeV. |
| Shower generation | Learn to generate new detector energy patterns from examples of single photon showers. | Compare generated and simulated showers by total deposited energy, number of hits, depth, width, and energy profiles. |

## Data and experimental setup

The Geant4 simulation models a tungsten and silicon calorimeter with 28 layers and a 32 × 32 grid of sensor cells per layer. Each event is stored as a list of hit locations and their deposited energies. The first design decision is how to turn those hits into model inputs while preserving useful information about shower shape.

I use the supplied training, validation, and test splits. Model choices are based on validation data, and final performance is reported on the held out test split.

## Notebook

Open [ExamAssignment.ipynb](ExamAssignment.ipynb) in Google Colab. Run the setup and data exploration cells first. The setup cell downloads the HDF5 datasets and the supplied evaluation helper.

**Status:** Work in progress. The notebook contains the assignment scaffold and exploratory plots. Model results will be added after training and evaluation.
