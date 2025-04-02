We analyze different classification methods to choose the one who leads to better results with the chosen dataset [1]. In most of them it was used GridSearch function to search for the best hyperparameters to use in our situation, only except for CNN and EEGNet. In this last one, were used configurations mentioned in recent articles appropriate to EEG analyzes. In each model we searched for the better parameters using GridSearch() function and performed the training of the model using the 3-Fold cross validation of the training set.

![steps2](https://github.com/user-attachments/assets/632198af-24cf-4b43-9a9f-4360513c4044)

### Support Vector Machine
Support Vector Machine (SVM) is a supervised algorithm capable of handling high-dimensional data effectively. The primary objective of SVM is to find the optimal hyperplane in an N-dimensional space that can separate data points into different classes in the feature space. This hyperplane aims to maximize the distance between observations belonging to different classes or minimize the distance between observations within the same class [2]. Depending on the type of hyperplane used, SVM can be categorized as linear or nonlinear. Linear SVM predicts a hyperplane as a straight line, while nonlinear SVM employs a hyperplane that is not a straight line. SVM has been widely used in various applications, including the classification of electroencephalogram (EEG) signals and seizure detection [3]. The studied parameters were 'C', 'kernel'and 'degree'.

### Linear Discriminant Analysis
Linear Discriminant Analysis (LDA) is a supervised method used for classification problems. It separates classes with multiple features through data dimensionality reduction. It is driven by the following criteria: maximizing the distance between the means of two classes and minimizing the variance within individual classes. The varying parameters were 'solver' and 'shrinkage'. LDA is particularly useful when the assumptions of multivariate normality and equal covariance matrices hold, making it a powerful tool for pattern recognition [4].

### K-Nearest Neighbour
In this model, we analyzed the hyperparameters 'n_neighbours', 'weights' and 'algorithm'. KNN is a non-parametric method that uses the proximity to make classifications or predictions about the grouping of an individual data point [5]. KNN algorithm classifies a point finding first the number of nearest neighbors. To find the neighbor, it makes use of metrics like Euclidean distance [6]. KNN is simple to implement and understand, yet it can be very effective for classification tasks, especially when the decision boundary is irregular. However, it can be computationally expensive for large datasets.

### Random Forest
Random forest is an effective integrated machine learning method combined with decision trees. The RF identification method is suitable for high-dimensional data and runs fast. This classification algorithm has a high degree of parallelization, which improves operational efficiency. This is an advantage for training on large quantities of EEG data [7]. In particular, the number of decision trees in the method has a large influence on the performance of the model, and for different categories of data, the number of decision trees is different when the performance of the model is optimal [7]. In this case, 'n_estimators', 'max_depth', 'min_samples_split' and 'min_samples_leaf' optimal values were studied.

### Convolutional Neural Networks
Although deep learning models are more complex, they can offer greater advantages when it comes to classifying and predicting EEG signals. They can be used to detect and predict the progression of some diseases such as Alzheimer’s disease, epilepsy, among others [8][9]. For these methods, initially the data is subjected to denoising and to feature engineering. Then the processed data is transformed into a two- or three-dimensional data, which serves as input into the CNN model. The CNN model will then be trained and optimized to achieve the best model according to the provided data [8]. Recent research has explored various formats for presenting EEG data in CNNs for classification tasks, including 1D, 2D, and 3D formats. [9]

In this method, we utilize an architecture designed for decoding raw EEG signals, employing 1D convolutions to effectively extract local features. The model consists of a Conv1D layer with 64 filters, kernel size 3, and ReLU activation, taking input of the specified shape, followed by a MaxPooling1D layer with pool size 2. This is followed by a Conv1D layer with 128 filters, kernel size 3, and ReLU activation, and another MaxPooling1D layer with pool size 2. Then, there is a Conv1D layer with 256 filters, kernel size 3, and ReLU activation, followed by a third MaxPooling1D layer with pool size 2. A Flatten layer reshapes the output, followed by a Dense layer with 256 units and ReLU activation, and a Dropout layer with a rate of 0.5. The final layer is a Dense output layer with units equal to the number of classes and softmax activation. The model is compiled with the Adam optimizer and trained using categorical cross-entropy loss, suitable for multi-class classification tasks. Performance evaluation is based on accuracy, assessing the proportion of correctly classified samples. This architecture emphasizes feature extraction and regularization techniques, ensuring robustness and adaptability, facilitating the development of accurate Brain-Computer Interface (BCI) systems.

### EEGNet
EEGNet algorithm is a compact convolutional neural network (CNN) for EEG-based BCIs [10]. Recent articles showed that EEGNet is robust enough to learn a wide variety of interpretable features over a range of BCI tasks [11]. EEGNet is used to process EEG signals and represent corresponding functional brain networks. It includes the preprocessing of the EEG signals, solving the inverse problem/reconstructing the cortical sources, computing the functional connectivity at source level, calculating the network measures and visualizing 2D and 3D brain networks. The software is carefully designed to enclose these different phases [12].

In this method, the architecture designed employs a combination of convolutions and depthwise separable convolutions to extract features effectively. The model consists of a Conv1D layer with 16 filters, kernel size 3, and same padding, followed by Batch Normalization. This is followed by a DepthwiseConv1D layer with kernel size 3 and same padding, another Batch Normalization, and an ELU activation. An AveragePooling1D layer with pool size 2 and a Dropout layer with a rate of 0.25 are applied next. Then, a SeparableConv1D layer with 32 filters, kernel size 3, and same padding is used, followed by Batch Normalization, ELU activation, another AveragePooling1D layer with pool size 2, and another Dropout layer with a rate of 0.25. A Flatten layer reshapes the output, followed by a Dense layer with 64 units, Batch Normalization, ELU activation, and a Dropout layer with a rate of 0.5. The final layer is a Dense output layer with units equal to the number of classes and softmax activation. The model is compiled with the Adam optimizer and trained using categorical cross-entropy loss, suitable for multi-class classification tasks. Performance evaluation is based on accuracy, assessing the proportion of correctly classified samples. This architecture leverages convolutions and depthwise separable convolutions, ensuring efficient feature extraction and robust performance, making it suitable for Brain-Computer Interface (BCI) systems.

## Results
After analyzing the classification report provided by each one of the mentioned models, that compares the results provided before and the results obtained by the model, we chose to proceed with Random Forest one. In the first step of training the models, the best parameters found with GridSearch as the metrics obtained were:

Parameters:

- max_depth: None
- min_samples_leaf: 1
- min_samples_split: 2
- n_estimators: 100

Metrics:

- Mean accuracy using cross validation: 0,69
- Test set accuracy: 0,5

Using this feature in the classification of the whole dataset initially used and the data acquired from the members of the group, we obtained such better results, as it is represented on Figures 7 and 8.

![results (2)](https://github.com/user-attachments/assets/bcc5036f-d908-4b1b-ab01-91e21b9faade)


![dataset (1)](https://github.com/user-attachments/assets/0512b273-e466-40e7-99dd-4a7a9c7c6f67)

References
[1] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10385593/
[2] https://www.geeksforgeeks.org/support-vector-machine-algorithm/
[3] https://link.springer.com/chapter/10.1007/978-981-15-5262-5_65
[4] https://www.ibm.com/topics/linear-discriminant-analysis
[5] https://www.ibm.com/topics/knn
[6] https://www.sciencedirect.com/science/article/pii/S1877050918320891?ref=pdf_download&fr=RR-2&rr=87b7cbdaca365bec
[7] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6393755/
[8] https://www.mdpi.com/1424-8220/24/3/877
[9] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6775768/
[10] https://iopscience.iop.org/article/10.1088/1741-2552/aace8c#jneaace8cf01
[11] https://pubmed.ncbi.nlm.nih.gov/29932424/
[12] https://ieeexplore.ieee.org/document/7146811