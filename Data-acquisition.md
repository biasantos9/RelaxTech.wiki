## Muse headband 
A Muse Headband is a device used to measure brain wave activity and acquire EEG signals. It is manufactured by InteraXon, a company based in Toronto, Ontario, Canada, that was founded in 2007 [4]. With the advantage of being low-cost and quick to set up, it is worn over the ears and connects to a companion mobile app via Bluetooth [1].

The Muse Headband has four sensors: a photoplethysmogram (PPG), an accelerometer, a gyroscope, and an oximeter, with a sample frequency of 256Hz. It includes four EEG channels (Fpz, AF7, AF8, TP9, and TP10 [1]) and one reference (Fz). This device is used to quickly achieve a high level of concentration and aids during the relaxation period [5]. The headset and the accompanying application are characterized by their biofeedback system, guided meditation, and sleep monitoring features. Additionally, Muse has its own app, Muse: EEG Meditation and Sleep.

Muse is also widely used for a variety of other applications ranging from health and wellbeing to scientific and medical research. These applications include the treatment of anxiety, ADHD (Attention Deficit Hyperactivity Disorder), and PTSD (Post-Traumatic Stress Disorder), as well as monitoring stress levels and promoting relaxation and mindfulness.

![acquisition](https://github.com/user-attachments/assets/6774ae35-4421-4ad1-abb0-8f947127472b)

### Stream data (Bluemuse)
Firstly, in the process of acquisition, we connected the Muse Headband to the computer via Bluetooth, connected to the interface of BlueMuse [2]. This software allows the connection to the Muse and the streaming of the EEG signal.

### Record data (LabRecorder)
The next step was to record the signals that were being streamed. For that, we used LabRecorder, a platform that allows the recording the signals that are being streamed. This software allows real-time streaming and saves the data in .xdf files that can be processed using Python, Matlab or EEGLab.

### Procedure
To record the signal the user was seated in a room with reduced noise in order to avoid any distraction. Three different procedures were executed:
The first one, with eyes open, in a neutral state and without any stimuli, being carried out first, to avoid lasting effects of a relaxed or concentrated mental state;
The second one, with eyes closed and listening to a meditation set, which included relaxing sounds and voice-guided meditation exercises;
The third one, with eyes open and playing a mathematical game, in a focused and stressed state.

## Dataset
The dataset we chose is highly approximately to the procedure we adopt on EEG acquisition. It is related to four participants and the signal is acquired in three different states: neutral, relaxed and concentrated. We chose to initially use this dataset to process a signal with less artifacts and errors, to verify our strategy so that we perform the same steps on our own EEG signal acquired. Similarly to our project, they used a Muse Headband with four channels (TP9, AF7, AF8 and TP10) to do the acquisition, making the results very approximate to our goal. The acquisition was made during 60 seconds in each file [3]. The following dataset was used:

https://www.kaggle.com/datasets/birdy654/eeg-brainwave-dataset-mental-state

The dataset is composed of different files named subject{x}-{state}-1.csv, each one related to one participant (from 1 to 4) and one an acquisition related to one state (neutral, relaxed or concentrated).

The acquisition protocol used in the signal acquisition of the dataset was similar to the one adopted in our group's EEG acquisition. For a neutral mental state, a test was carried out without any stimuli - being carried out first, before other test or stimulus, to avoid lasting effects of a relaxed or concentrated mental state. In the relaxation task, the condition implemented for the study subjects was to listen to low-speed music and sound effects designed to aid meditation, while receiving instructions for muscle relaxation and rest. Finally, for concentration, the subjects were instructed to perform the "cup game" in which a ball was hidden under one of three cups, which were then changed positions, with the aim of following the path of the ball and matching its final location.

Lastly, to simulate a real-time acquisition, we made a continuous analysis (pre-processing, feature extraction and classification) of chucks of three seconds of the dataset that runs in loop so that we can evaluate the predictions made and have a more reliable and natural result, more approximate to the goal of the project. After that, we perform the exact same steps with the data acquired from the members of the group, instead of using the dataset.

References
[1] https://anushmutyala.medium.com/muse-101-how-to-start-developing-with-the-muse-2-right-now-a1b87119be5c
[2] https://www.krigolsonlab.com/working-with-muse.html
[3] https://github.com/jordan-bird/eeg-feature-generation
[4] https://en.wikipedia.org/wiki/Muse_(headband)
[5] https://choosemuse.com/blogs/news/new-study-mindfulness-using-a-wearable-brain-sensing-device-for-healthcare-professionals-during-a-pandemic-to-manage-burnout