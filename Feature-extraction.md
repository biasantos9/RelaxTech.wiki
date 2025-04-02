## Fast Fourier Transform
A signal is a sequence of samples in the time domain. The Fourier Transform is used to perform a spectral decomposition of the signal, leading to the conclusion that a signal is composed of the sum of sinusoids of different frequencies. The Fourier Transform can be applied through the Discrete Fourier Transform (DFT). The time domain contains the samples of the signal, whereas the frequency domain represents the spectrum of the sinusoids that construct the signal. [1] The Fast Fourier Transform (FFT) algorithm, revolutionized the computation of the Discrete Fourier Transform (DFT), making it computationally efficient.

The fft() function in libraries like NumPy and SciPy implements various FFT algorithms efficiently. It takes a sequence of samples as input and computes the Fourier Transform, providing the frequency spectrum as output. When the input signal consists of real-valued data, the resulting spectrum exhibits symmetry. Specifically, the positive frequencies mirror the negative frequencies. Leveraging this symmetry, the rfft() function computes only the positive frequencies and is more computationally efficient for real-valued inputs. This optimization reduces both computation time and memory usage, making it particularly useful in our application.

Spectral analysis is a widely used method for extracting valuable information from EEG signals. By analyzing the power spectral density (power spectrum) of the signal, spectral analysis can provide insight into the frequency composition or the distribution of signal power over frequency [2]. By computing the power spectral density (PSD) of EEG signals using FFT, we can discern frequency components associated with various brain activities.

In practical applications like determining absolute power within specific frequency ranges, numerical integration techniques like the composite Simpson's rule are often employed. This method divides the area under the power spectrum curve into smaller segments and approximates the integral using Simpson's rule, providing an accurate estimation of the absolute power within desired frequency bands. [3]

## Welch method
This method is a commonly used technique in spectral analysis of signals. It involves dividing the signal into overlapping or non-overlapping time segments and then separately computing the Fourier transform of each segment. The overlapping time segments are applied to reduce the temporal variability of the signal, thus improving the estimation of the frequency spectrum. By averaging the frequency spectra calculated for each time segment, the inherent variance in the signal is reduced, resulting in a smoother and more accurate estimation of the power spectrum. However, this averaging also entails a reduction in frequency resolution, as shorter time segments may not capture fine frequency details [4][5][6][7].

The Welch method provides an effective tool for mitigating temporal variability in the signal and obtaining a more reliable representation of the signal's spectral content, at the expense of lower frequency resolution compared to techniques that do not employ temporal segmentation.

## Multitaper method
In the multitaper method, different tapers are applied to the EEG signal, resulting in various tapered signals. This technique is utilized to shape the temporal portion of the measurement data, thereby minimizing edge effects that lead to spectral leakage in the FFT (Fast Fourier Transform) spectrum. Proper utilization of Window Functions enhances the spectral resolution of the frequency-domain outcome [8]. In essence, tapering serves to enhance the accuracy of frequency analysis by mitigating interferences caused by abrupt transitions at the input data's boundaries. By employing multiple tapers, the method leverages their distinct frequency resolutions and statistical properties to attain a more robust estimation of spectral content [9]. Subsequently, the FFT is applied to all these tapered signals, and their averages are computed, yielding the final spectrum.

The multitaper method combines advantages such as high frequency resolution and low variance [9][10]. It is expected that for noisy data, multitaper spectral estimation is more robust than Welch's method; however, if the data isn't that noisy, the result should be close to the one obtained using Welch's method. Additionally, multitaper analysis requires the signal in the time domain to apply different tapers and then perform the FFT of each one [11].

![multitaper](https://github.com/user-attachments/assets/cdc06382-2c30-4f71-8978-cf04795558a6)

We chose to employ the Multitaper method with bandwidth of three for analyzing the EEG data obtained with a Muse Headband due to its distinct advantages over other techniques, such as the Welch method. Multitaper offers higher frequency resolution and reduced variance, making it particularly robust in noisy data environments, such as the one in which our data acquisition occurred.

In this context, bandwidth refers to the range of frequencies around each target frequency that are smoothed together. A bandwidth of three means that for each target frequency, this technique considers the range of frequencies from ±1.5 Hz around it. This approach allows a good balance between resolution and variance by smoothing the spectral estimate over this range.

## Feature selection
By leveraging the advantages of the Multitaper method, we aim to extract comprehensive information that can effectively discriminate between different neurological conditions, then the selected features for application to the classification models originate all from the multitaper method. Among these features are:

- The mean which represents the average value of the signal across time;
- The average power, which quantifies the overall power present in the signal;
- The variance, which measures the spread or dispersion of the signal values around the mean;
- The kurtosis, which assesses the peakedness or flatness of the signal distribution, indicating the presence of extreme values [12];
- The skewness indicates the asymmetry of the signal distribution, identifying whether it is skewed to the left or right [12];
- The theta, alpha, beta, and gamma wave powers, which represent the power levels within specific frequency bands

Evaluating the results using each one of this features in the classification task, we chose to select beta power since it demonstrated distinctive better resutls in comparison to the remaining features, separating better the three mental states.

References
[1] https://towardsdatascience.com/learn-discrete-fourier-transform-dft-9f7a2df4bfe9
[2] https://www.mdpi.com/1424-8220/24/3/877
[3] https://www.intmath.com/integration/6-simpsons-rule.php
[4] https://raphaelvallat.com/bandpower.html
[5] https://www.researchgate.net/publication/263477119_Methods_of_EEG_Signal_Features_Extraction_Using_Linear_Analysis_in_Frequency_and_Time-Frequency_Domains
[6] https://www.youtube.com/watch?v=YK1F0-3VvQI
[7] https://www.techscience.com/cmc/v67n3/41590/html
[8] https://www.ni.com/en/support/documentation/supplemental/06/software-filtering--windowing---general-analog-concepts.html
[9] https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5343535/
[10] https://raphaelvallat.com/bandpower.html
[11] https://prerau.bwh.harvard.edu/multitaper/
[12] https://www.datacamp.com/tutorial/understanding-skewness-and-kurtosis