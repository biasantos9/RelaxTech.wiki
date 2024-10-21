After the raw signals are acquired from the scalp, they need to be filtered to perform noise removal and data filtering through preprocessing. The EEG signal analysis involves a four-stage process: acquisition, denoising (or preprocessing of the signal), feature extraction, and finally, classification [2].

The preprocessing stage is quite challenging due to the difficulty, most of the time, in removing a significant portion of the noise that constitutes the signal. This process involves applying a high-pass filter, a low-pass filter, and a notch filter. Artifacts may be triggered by various factors, such as head motion, external stimuli (sound and light), and connectivity between the Muse and the scalp [3].

The feature extraction phase has been studied using different methods: Fast Fourier Transform (FFT), the Welch method, and the Multitaper method, as will be explained later on. The features extracted were chosen to enhance the differences of this same feature in the three states under evaluation - concentrated, relaxed, and neutral - to improve the classification task.

After that, the classification was done using various models to evaluate their fitting, both to the dataset and to our data, varying several parameters of each one. These models include Support Vector Machine (SVM), Linear Discriminant Analysis (LDA), K-Nearest Neighbour (KNN), Random Forest (RF), Convolutional Neural Networks (CNN), and EEGNet.

The main goal is to understand the best combination of feature extraction method and classification model in order to obtain the best possible metrics in the classification of EEG data.

![steps](https://github.com/user-attachments/assets/99896cc0-e1a2-4338-a104-59ff1f377d8d)

References:
[1] https://www.sciencedirect.com/science/article/pii/S1877705812022114
[2] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10385593/
[3] https://www.sciencedirect.com/science/article/pii/S1877705812022114