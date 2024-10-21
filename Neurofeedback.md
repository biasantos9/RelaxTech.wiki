After EEG signal acquisition, processing and classification, the resulting labels were used in the final step of this project, a neurofeedback system designed to promote the relaxation capacity and identify concerning stressing periods [1,2].

A neurofeedback system was thus created using the Arduino Uno and a small circuit, as represented on Figure 9. This feedback can be considered an attempt at real-time simulation, as the pre-processing, feature extraction, and classification are done by analyzing the EEG in 3-second blocks, allowing for a more detailed analysis. Each block is assigned a 0 or 1 label, which is then sent to the Arduino [3].

In this manner, the hypothesis is that if the subject is in a state other than relaxed, label 0 is sent, causing the red LED to light up. Conversely, when the subject reaches the optimal state of meditation, the arduino receives label 1, which turns off the red LED and turns on the green one. This allows the subject to ascertain their progress without being overly stimulated, thus preventing the loss of concentration.

![Circuito_Neurofeedback](https://github.com/user-attachments/assets/615849a5-af03-4144-89d6-65ffb6333746)


The main goal of our project is to promote a healthy relaxation period for our users. For that, we wanted them to remove technological devices such as mobile phones, computers, or any other device that promotes entertainment, addiction, and distraction. Therefore, one of the next steps would be to integrate our system developed with the Arduino UNO into a small wearable device that allows the user to focus solely on their attempt to relax, removing any other stimuli that do not align with this goal.

A wristband might be the simplest and most suitable device, or even a watch, featuring a simple interface that displays a green or red LED, as mentioned earlier, depending on the user's state. This way, the attempt to relax is separated from any other device with different purposes, ensuring that the user is in the most conducive environment for their exercise.

References
[1] https://www.researchgate.net/publication/353593373_Design_of_a_Neurofeedback_Training_System_for_Meditation_Based_on_EEG_Technology
[2] https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2013.00688/full
[3] https://www.learnrobotics.org/blog/communication-between-arduino-python/