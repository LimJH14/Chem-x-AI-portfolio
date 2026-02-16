# Chem-x-AI Portfolio
Chemical Yield Prediction (v1)

This project builds a simple machine learning model to predict chemical reaction yield using:

* Temperature
* Concentration

Implemented in Python using Scikit-learn Linear Regression.

---

## Experiment Overview

A synthetic dataset representing reaction conditions was used to train a regression model.

### Features

* Temperature
* Concentration

### Target

* Reaction Yield

The model learns a relationship of the form:

yield = a × temperature + b × concentration + c

---

## My Engineering Hypothesis (Before Inspecting Model)

By visually examining the dataset trends:

* Yield increased significantly with temperature
* Yield changed more gradually with concentration

Based on this observation, I predicted:

* Temperature coefficient would be relatively large
* Concentration coefficient would be smaller

This reflects a process intuition that temperature may dominate reaction kinetics.

---

## Model Findings

After training, the learned coefficients were inspected and compared against the hypothesis.

This step helped connect:

* Human intuition
* Data-driven learning

and demonstrated how machine learning can validate or challenge engineering assumptions.

---

## What I Learned

* How regression models form mathematical relationships
* How to inspect model parameters
* Translating physical intuition into testable hypotheses
* Comparing human reasoning vs machine-learned results

---

## Next Development Steps

* Use real experimental datasets
* Explore nonlinear models
* Add visualization of coefficient sensitivity
* Extend to multi-variable reaction systems

---

This repository represents the first step in my journey integrating Chemical Engineering with Artificial Intelligence.
