EEG data are inherently nonstationary and susceptible to various sources of noise, notably frequency interference. Consequently, the effective removal of noise from raw EEG data is imperative to extract meaningful information that accurately reflects brain activity and states. This noise can originate from voluntary or involuntary movements of the patient ocular artifacts, muscle artifacts, cardiac artifacts, and instrument artifacts, which require the use of filtering and/or computational methods to be removed from EEG data [5]. In recent years, approaches based on machine learning have attracted considerable attention due to their exceptional capability to unveil underlying patterns within noisy EEG recordings for various applications [1].

Considering the main objective of our project, we selected the theta, alpha, beta, and gamma brain waves study, which are related to a more relaxed state, an alert and conscious state, and a state of high reasoning and problem-solving, respectively. For that, we used a low-pass filter, an high.pass filter and, lastly, a notch filter.

## Low pass
Low pass filters filter out frequencies above a certain threshold, chosen to be 90Hz, letting lower frequencies pass through. It is absolutely necessary during digital recording of EEG (or any signal), because of a phenomenon known as aliasing. This occurs when a high-frequency signal is sampled at a rate lower than the frequency of the signal, and the result is an artifact (an artificial signal that distorts our true signal) at a much lower frequency than the actual high-frequency source [4]. Aliasing causes high-frequency noise to be represented in the data as low-frequency artifacts, representing the most critical aspect for EEG analysis [4].

## High pass
In addition to the low-pass filter, a high-pass filter with a frequency of 4Hz was also applied, allowing the removal of delta waves, which are related to states of deep sleep and areas outside the scope of this study. Besides filtering these type of wave, this filter also helps to eliminate low-frequency noise and artifacts.

## Notch
The notch filter selectively removes activity that arises from electrical interference such as wires and equipment. Below is an example of electrical artifact with the notch filter turned off [3]. This filter was applied to attenuate a narrow and specific range of frequencies. In this case, the cutoff frequency was set at 50Hz to confirm the elimination of noise originating from other electronic devices.

![originalfiltered](https://github.com/user-attachments/assets/66f491f9-df2a-4bd2-ba8c-62d07169c765)

After filtering the signal with the previous filters we can conclude that the signal has a baseline at approximately zero. This removes the baseline noise that shifts the waves due to origin noise, allowing subsequent analysis and classification of the signal to focus solely on the information of interest.

References
[1] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10674710/
[2] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8615531
[3] https://www.learningeeg.com/montages-and-technical-components
[4] https://neuraldatascience.io/7-eeg/erp_filtering.html
[5] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8615531/