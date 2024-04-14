# Lab 9: Analyzing the Mexico City Earthquake

## Overview and Goals
* In this lab we are going to analyze the seismic data from the devastating 1985 earthquake in Mexico City. Using Fourier transform to identify the dominant frequencies of the seismic waves, we are going determine the frequency spectrum of the seismic data. 

## Part 1: Earthquakes from 1984-1986 
* In this section, we download data that tells us the location, magnitude, and time of earthquakes. From here we plot the latitude vs. longitude of earthquakes on the surface of Earth. 

``` python 
plt.scatter(equakes['longitude'], equakes['latitude'],s=equakes['mag'])
plt.xlabel('Longitude')
plt.ylabel('Latitude')
plt.title('Earthquakes from 1984-1986')
plt.show()
```
* The graph shows earthquakes that occur actors the globe, if we notice, we can see that these earthquakes take place near the tectonic plate lines. 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/aa658544-c7d6-46bb-853a-e0df27a4c773)

* By creating a histogram of the magnitudes of the earthquakes, we can notice the severity of the earthquakes, and infer just how fatal they were based on their magnitude. The greater the magnitude, the more powerful the earthquake and the more damage done. 

``` python 
mybins = np.arange(2, 9.0, 0.5)
plt.hist(equakes['mag'], bins=mybins, color='magenta')
plt.yscale('log')
plt.xlabel('Magnitudes')
plt.ylabel('Frequency')
plt.yscale('log')
plt.title('Distribution of Earthquake Magnitudes')
plt.show()
``` 
* The distribution of the magnitudes: 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/c9a40916-924b-442f-a9e9-5c85a79bc149)

## Part 2: Analyze the Seismic Waves
* The seismic waves of the earthquakes can be analyzed by reading in a file that contains the measurement number, time of measurement, acceleration, velocity, and displacement of the seismograph data. 
* After reading in and printing the table to see the names of the columns in the data, we need to plot the amplitude, velocity, and displacement vs. time in a plot. 
``` python 
plt.subplot(3,1,1)
plt.plot(Mexico['time'], Mexico['accel'])
plt.xlabel('Time')
plt.ylabel('Acceleration (cm/s^2)')
plt.title('Amplitude of Acceleration vs. Time')

plt.subplot(3,1,2)
plt.plot(Mexico['time'], Mexico['vel'])
plt.xlabel('Time')
plt.ylabel('Velocity (cm/s)')
plt.title('Amplitude of Velocity vs. Time')

plt.subplot(3, 1, 3)
plt.plot(Mexico['time'], Mexico['displ'])
plt.xlabel('Time')
plt.ylabel('Displacement (cm)')
plt.title('Amplitude of Displacement vs. Time')

plt.tight_layout()
plt.show()
``` 
* From the graph, we can see that the amplitude of the acceleration, velocity, and displacement are very similar
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/caa98537-3929-4adb-aba1-2d24045a470d)

* Now we need to plot the Fourier spectrum of these three components using fft. * * To calculate the FFT we use the code:
``` python 
acceleration_fft = np.fft.fft(Mexico['accel'])
velocity_fft = np.fft.fft(Mexico['vel'])
displacement_fft = np.fft.fft(Mexico['displ'])
```
* We are more interested in the dominant frequencies in the acceleration, velocity, and displacement so that we can actually observe and notice the dominant frequencies. 
* The following code produces the plot that does so: 
plt.subplot(3, 1, 1)
plt.plot(frequencies[:N//2+1], (acceleration_fft[:N//2+1]))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title(' Acceleration Dominant Frequencies')
plt.xlim(0, 7000)

plt.subplot(3, 1, 2)
plt.plot(frequencies[:N//2+1], (velocity_fft[:N//2+1]))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Velocity Dominant Frequencies')
plt.xlim(0, 7000)

plt.subplot(3, 1, 3)
plt.plot(frequencies[:N//2+1], (displacement_fft[:N//2+1]))
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')
plt.title('Displacement Dominant Frequencies')
plt.xlim(0, 7000)

plt.tight_layout()
plt.show()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/081444d1-1d4a-4b4e-b491-5f6f0ad7977c)

## Part 3: Recommending Changes in Construction Practices
**Questions**
1. Based on this, what size buildings would resonate if another similar earthquake struck near Mexico City?
* Based on the formula T = 0.1 x Nstories, where T is the resonant period in seconds, we can rearrange to find the number of stories that would resonate if another earthquake struck near Mexico City. Using this formula at 0.5 Hz, 20 stories high would resonate, and using this formula at 2 Hz, 5 stories high would resonate. This means that buildings between 5 and 20 stories tall would be at risk from seismic waves of these frequencies. 

2. What changes, if any, would you recommend to the building code regarding the construction of new multistory buildings? Justify your response.
* We can introduce requirements for seismic dampers that can reduce the amplitude of oscillations during earthquakes for buildings between 5-20 stories range. 
* Consider height restrictions or require additional safety measures for buildings that are between 5 and 20 stories because they are at a more significant risk. 