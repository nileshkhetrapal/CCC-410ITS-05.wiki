Deliverable statement: The goal of this sprint is to create the base Maling/Benign classifier and build the repository of the reports.

Objectives:

1. Test Classification
  
2. Repository of malware reports
  

Tasks:

 1. Building a test malign/benign repository

2. Building a test reports repository
  
3. Finalising on the websites that are okay to be copied from
  
4. Build the web scraper
  
5. Download the files and build the repository
  
6. Build and test the base algorithm as POC
  

The byteplot script written is a machine learning script that classifies executable files as either "Malign" or "Benign". The script first loads the executables from two folders named "Malign" and "Benign" respectively. The bytecode of each executable is plotted using the "plot_bytecode" function, which returns a grayscale image of the bytecode. The images of the bytecodes from both the "Malign" and "Benign" folders are then concatenated and labeled accordingly. The labels are then encoded using the "LabelEncoder" class from scikit-learn. The data is split into training and test sets using an 80-20 split, and the training data is reshaped and scaled to fit the TensorFlow Keras model.

The TensorFlow Keras classifier is then created using a sequential model with three dense layers. The first two layers have 32 and 16 neurons respectively and use the ReLU activation function. The output layer has a single neuron with the sigmoid activation function. The model is then compiled with an Adam optimizer and binary cross-entropy loss function. The model is finally trained on the training data and the accuracy is calculated on the test data.

This script will help classify malwares as "Malign" or "Benign" by using the byteplot image of the executable's bytecode as the input to the classifier. The classifier will use this input to predict whether the executable is malicious or benign, based on patterns it has learned from the training data.

```python
'''
The goal of this script is classify an executable as either benign or malicious.
The script uses a byteplot to represent the executable as a 2D array of bytes.
The byteplot is then fed into a neural network to classify the executable.
The trained model is then used to make predictions on the new data.
'''
import os
import sys
import numpy as np
import tensorflow as tf
import matplotlib.pyplot as plt
from sklearn.preprocessing import LabelEncoder
from sklearn.preprocessing import MinMaxScaler

# Helper function to plot the bytecode of an executable
def plot_bytecode(executable):
    with open(executable, 'rb') as f:
        bytecode = f.read()
        plt.plot(bytecode)
        return plt.imshow(bytecode, cmap='gray')

# Load the Malign and Benign executables
malign_executables = [os.path.join('Malign', f) for f in os.listdir('Malign')]
benign_executables = [os.path.join('Benign', f) for f in os.listdir('Benign')]

# Plot the bytecodes and create labels
malign_bytecodes = [plot_bytecode(f) for f in malign_executables]
benign_bytecodes = [plot_bytecode(f) for f in benign_executables]
bytecodes = np.concatenate((malign_bytecodes, benign_bytecodes))
labels = ['Malign'] * len(malign_bytecodes) + ['Benign'] * len(benign_bytecodes)

# Encode the labels
encoder = LabelEncoder()
labels = encoder.fit_transform(labels)

# Split the data into training and test sets
train_data = bytecodes[:int(0.8 * len(bytecodes))]
train_labels = labels[:int(0.8 * len(labels))]
test_data = bytecodes[int(0.8 * len(bytecodes)):]
test_labels = labels[int(0.8 * len(labels)):]

# Reshape the data to fit the TensorFlow Keras model
train_data = train_data.reshape(-1, np.prod(train_data.shape[1:]))
test_data = test_data.reshape(-1, np.prod(test_data.shape[1:]))

# Scale the data to the range [0, 1]
scaler = MinMaxScaler()
train_data = scaler.fit_transform(train_data)
test_data = scaler.transform(test_data)

# Build the TensorFlow Keras classifier
model = tf.keras.Sequential()
model.add(tf.keras.layers.Dense(32, activation='relu'))
model.add(tf.keras.layers.Dense(16, activation='relu'))
model.add(tf.keras.layers.Dense(1, activation='sigmoid'))

model.compile(optimizer='adam', loss='binary_crossentropy', metrics=['accuracy'])

# Train the classifier
model.fit(train_data, train_labels, epochs=100, batch_size=32,
          validation_data=(test_data, test_labels),
          callbacks=[tf.keras.callbacks.EarlyStopping(patience=3)])

# Evaluate the classifier
test_loss, test_acc = model.evaluate(test_data, test_labels)
print('Test Accuracy:', test_acc)

# Save the classifier
model.save('byteplot_classifier.h5')


```