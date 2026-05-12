\# 🦅 Project Raven: Deep Learning for Water Potability

\*\*"Piercing through chemical noise to find the truth of potability."\*\*



\## 1. The Philosophy of Project Raven

In chess, a victory is rarely the result of a single move, but rather the cumulative strength of a well-placed pawn chain. Similarly, \*\*Project Raven\*\* treats data science as a systematic arrangement of logical layers. While image data (like MNIST) offers clear spatial signals, water quality data is "shadowy" and non-linear. This project utilizes an Artificial Neural Network (ANN) to calculate the hidden interactions between 9 distinct chemical features.



\---



\## 2. The Systematic Algorithm (The Pawn Structure)

To achieve a reliable prediction, we followed a strict, logical pipeline:



\### 🧪 Stage 1: Data Imputation \& EDA

We identified significant "blind spots" in the dataset:

\* \*\*Sulfate:\*\* 23.8% Missing

\* \*\*pH:\*\* 15.0% Missing

\* \*\*Strategy:\*\* We utilized \*\*Median Imputation\*\*. This robust "middle-ground" approach ensures that extreme chemical outliers do not divert the model's internal logic.



\### ⚖️ Stage 2: Stratified Balance

In a world of "emotional blackmail" and noisy data, balance is essential. We used \*\*Stratified Splitting\*\* to ensure the 60:40 ratio of \*Non-Potable\* to \*Potable\* water was perfectly preserved in both training and testing sets, preventing the model from becoming biased.



\### 📏 Stage 3: The Equalizer (Scaling)

Because features like `Solids` exist in the thousands while `ph` exists in single digits, we applied \*\*Standardization\*\* (`StandardScaler`). This levels the battlefield, ensuring every chemical feature has an equal "voice" in the neural network.



\---



\## 3. The Model: "Inverse Funnel" ANN

We moved beyond traditional Machine Learning (Random Forest) to a higher-capacity ANN architecture. By starting with a smaller layer and expanding, we forced the model to project 9 simple features into a complex, high-dimensional space.



\*\*Architecture:\*\*

\* \*\*Input:\*\* 9 Chemical Features

\* \*\*Hidden Layer 1:\*\* 64 Neurons (ReLU) + Dropout (0.2)

\* \*\*Hidden Layer 2:\*\* 128 Neurons (ReLU) + Dropout (0.1)

\* \*\*Output:\*\* 1 Neuron (Sigmoid)



\### 🏆 The Winning Move (Hyperparameters)

Through an exhaustive \*\*Grid Search\*\*, the Raven found its optimal flight path:

\* \*\*Optimizer:\*\* Adam (Adaptive Moment Estimation)

\* \*\*Learning Rate:\*\* $0.0001$

\* \*\*Batch Size:\*\* 16 (Stochastic noise to escape local minima)

\* \*\*Final Stability Accuracy:\*\* \*\*\~68.29%\*\*



\---



\## 4. Key Insights

\* \*\*The Bayes Error Limit:\*\* Unlike MNIST where 98% is possible, Water Potability is "noisy." Achieving \~68% represents a model that has learned the maximum signal available without over-fitting to the noise.

\* \*\*Non-Linear Truth:\*\* Correlation analysis showed near-zero linear relationships, confirming that Deep Learning's non-linear activation functions were mandatory for success.



\---



\## 5. How to Run

1\. Clone the repository.

2\. Ensure `water\_potability.csv` is in the root directory.

3\. Install dependencies:

&#x20;  ```bash

&#x20;  pip install pandas scikit-learn tensorflow seaborn matplotlib

