# **SpectroCNN: Audio Classification with CNN**

## Problem Statement

Audio data contains rich information that can be used to identify patterns such as environmental sounds or machine behavior. However, raw audio signals are difficult to interpret directly using traditional machine learning methods.

The problem addressed in this project is to build a system that can **classify audio signals into different categories** by learning patterns from sound data in an efficient and automated way.


## Solution

This project uses a **Convolutional Neural Network (CNN)** to classify audio signals. Since CNNs work well with images, audio signals are first converted into **Mel spectrograms**, which represent sound in a visual (time-frequency) format.

The model learns patterns from these spectrograms and predicts the correct class of the input audio.




## Dataset
Due to size limitations, the dataset is not included in this repository. Download these and place the data in the project directory before running the code.

It is available at:
[https://mega.nz/folder/LzQQUIDa#DXOn2VGeDJHOq64DFdvdEw](https://mega.nz/folder/LzQQUIDa#DXOn2VGeDJHOq64DFdvdEw)

The folder contains:
* **Original Data** – Full ESC-50 dataset
* **Processed Data** – Filtered subset with selected classes
* **Split Data** – Training, validation, and test sets




### Original Dataset

The project is based on the **ESC-50 dataset**, which is a collection of environmental audio recordings. It contains **50 different sound classes** across categories such as animals, natural sounds, human activities, and urban noises.


### Dataset Preparation

For this project, the full dataset was not used directly. Instead, a **subset of relevant audio classes** was selected to better align with the objective of audio classification.

The following steps were performed:

* Selected a subset of **urban and mechanically relevant sound classes**
* Removed unrelated categories (such as animals and natural sounds)
* Organized the data into a **clean and independent folder structure**
* Created a metadata file for easy mapping between audio files and labels

This resulted in a **smaller, focused dataset** that is easier to work with and suitable for training a CNN model.

---

### Final Dataset Structure

The processed dataset was stored in a structured format:

```text id="l4h3qv"
data/
├── audio/
└── metadata.csv
```

This structure ensures that the dataset is **self-contained and reusable**, without requiring access to the original ESC-50 dataset.



## What is Done in This Project

### Data Collection

<p align="center">
<img src="plots/LabelDistribution.png" width="600" height="400">
</p>


* The ESC-50 dataset was used as the base dataset.
* A subset of relevant classes was selected to create a focused dataset.
* The final dataset was organized into a clean and independent structure.

### Exploratory Data Analysis (EDA)

Basic analysis was performed to understand the dataset:

* Checked class distribution
* Visualized waveform samples
* Generated spectrograms

<table>
  <tr>
    <td align="center">
      <img src="plots/AudioForEachClass.png" width="550" height="400">
    </td>
    <td align="center">
      <img src="plots/MelSpectrogram.png" width="450" height="400">
    </td>
  </tr>
</table>


### Data Splitting

The dataset was split into three parts:

* Training set
* Validation set
* Test set

Each class was equally distributed across all splits to ensure balanced learning and fair evaluation.

### Prediction

* Audio signals were converted into Mel spectrograms
* Spectrograms were used as input to the CNN
* The model predicted class probabilities
* Predictions were visualized along with actual labels

#### Sample prediction
<p align="center">
<img src="plots/SamplePrediction.png" width="1000" height="500">
</p>

## Results and Conclusion

The model was able to learn meaningful patterns from audio data and perform classification across multiple sound categories. The use of spectrograms allowed the CNN to capture time-frequency information effectively.

Although the dataset is relatively small and some classes are similar, the model demonstrates that **audio classification using CNNs is feasible and effective**. The project also shows how raw audio can be transformed into a format suitable for deep learning.

This work can be extended further by using larger datasets, improving model architecture, or applying the approach to real-world applications such as anomaly detection or sound monitoring systems.
