# Part 1 
## Overview 
* In this lab, the primary focus was to develop an understanding of Fourier Transforms; a tool used in signal processing. Fourier transforms allow us to break down complex signals into sine and cosine waves, these can reveal frequencies otherwise not seen. 
## Goals 
* Apply Fourier Transforms to real-world data. 
* Sum up sign waves to highlight the concept of the Fourier series. 
* Explore the qualities of different musical instruments through their frequency. 

## Part 1: Summing Cosine Functions
* In part 1, we needed to create a graph of 3 different cosine functions; the general form of the cosine function is y(t) = Acos(𝜔𝑡+𝜙).
* The code below shows all three curves with different amplitude, angular frequencies, phase shifts, and the sum of all three cosine functions. 

``` python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# set up the three cosine curves
omega = np.array([np.pi, 2*np.pi, 4*np.pi])
Amplitude = np.array([0.5,1,0.75])
phase_shifts = np.array([np.pi/2 , np.pi , 3*np.pi / 2])

cosine_curves = [Amplitude[i] * np.cos(omega[i] * t + phase_shifts[i]) for i in range(3)]
sum_wave = np.sum(cosine_curves, axis=0)

plt.plot(t, cosine_curves[0], label='Cosine 1', color = 'black')
plt.plot(t, cosine_curves[1], label='Cosine 2', color = 'magenta')
plt.plot(t, cosine_curves[2], label='Cosine 3', color = 'orange')
plt.plot(t, sum_wave, label='Sum of Cosines', color = 'green')
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')
plt.grid()
plt.legend()
plt.show()
```

* This code creates the plot:
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/15b5b7f4-4682-4a41-9b18-6cbdcbe27593)
* This graph is significant because these are our cosine waves before undergoing the Fourier Transform. 

## Part 2: Compute the Fourier Transform of Your Summed Wave
* In this section, we used the FFT function from numpy in order to compute the Fourier transform of the sum of all three cosine waves that were just graphed. 
* To do so, we used code: 

``` python 
from numpy.fft import fft
# get the FFT of the summed wave
# save the output into the variable Y

Y = fft(sum_wave)
#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0]) * (n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2)) * df


# create a figure showing power versus frequency
plt.grid()
plt.plot(frequency[0:-1], power, color = 'magenta', label = 'Fourier Transformation')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.legend()
plt.show()
``` 
* This creates the graph: 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/8cd27dca-5ef8-48d2-b30b-6c094b17d4fe)

**Questions**
1. Which frequencies have a significant amplitude (coefficient > 0.10)?
* Significant amplitudes are observed at the frequencies that correspond to the angular frequencies of the three cosine waves that were graphed in part 1. Their angular frequencies are pi, 2pi, 4pi radians per second. 

2. How do these frequencies relate to the frequencies of the three waves that you used to create ```sumwave```?
* The significant frequencies in the Fourier transform of "sumwave" relate to the individual cosine waves that were previously graphed. Each peak in the spectrum represents the sum of the frequencies from the individual waves, and from this, it creates a new signal.

3.  How does the amplitude of the Fourier coefficients relate to the amplitude of the three cosine waves that were summed to create ```sumwave```?
* The frequencies with higher amplitudes contribute more significantly to the overall amplitude of the "sumwave" function. 

## Part 3: Analyzing the Periodicity in Sunspots
* By using the data file sunspots.txt, we can create a plot of the # of sunspots versus month, and we can estimate the period of the sunspot cycle. 

* Here we are reading in the file, and saving the month as month, and the number of sunspots as nspots. This is so it is easier to graph the data from the file. 

``` python
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
data = np.loadtxt("sunspots.txt", dtype = float)
month = data[:,0]
nspots = data[:,1]
```

* Here is the code to create the graph:
``` python 
plt.plot(month, nspots, color = 'magenta')
plt.xlabel('Month')
plt.ylabel('Number of Sunspots')
plt.grid()
plt.show()
``` 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/e4263f47-97b1-440f-9476-7fd49b40c716)

* This graph shows the months vs. number of sunspots 
* From here we need to analyze the number of sunspots but now we are going to use the Fourier Transform. 
* The following code is going to create a graph that uses fft function to compare the period of the signal, to the power of the signal:

``` python 
Y_sunspots = fft(nspots)

power_sunspots= np.abs(Y_sunspots[1:int(n/2)]) / (n/2 + 1)

# convert the frequency to period: period = 1/frequency
period = 1/frequency
# plot the power versus period, rather than versus frequency
plt.plot(period[0:-1],power_sunspots)
plt.xlabel('Period')
plt.ylabel('Power')
plt.title('Power vs. Period')
plt.grid()
plt.show()

```
* This creates a graph that shows the dominant periods of the sunspots; results are plotted as power versus period.
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/8968bd8c-b8fc-436f-b0d2-a12e7f138e07)

## Part 4: Build A Square Wave From Cosine Functions 
* In this section, we continued to explore the Fourier series concept by attempting to approximate a square wave using a series of sine functions. This example showed how even non-trigonometric functions/shapes can be represented as sums of sine and cosine waves.
* The following code shows how to create a square wave: 
``` python 
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

sum_wave_square = np.zeros_like(t)
# try adding 50 sine functions together

for i in range(50):
  k = 2 * i + 1
  amplitude = 4 / (k*np.pi)
  frequency = k * w0
  sum_wave_square += amplitude * np.sin(frequency * t )
  # compute a new sine function

  # plot the sine versus time

  # add the new function to the sum
plt.plot(t, sum_wave_square)
plt.xlabel('Time')
plt.ylabel('Amplitude')
plt.grid(True)
plt.show()
```
* This creates the square wave: 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/3f352191-50dc-4f88-89f5-6d69224086b0)

## Part 5: Analyzing Sound of Musical Instruments
* Using the wget command again, we download two sound files that represent the same notes played on a trumpet and piano. We are going to plot both of these waveforms using the following code:
``` python 
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt
# load files
piano_data = np.loadtxt("piano.txt", dtype = float )
trumpet_data = np.loadtxt("trumpet.txt" , dtype = float)
# This is how we plot the waves:
plt.subplot(2,1,1)
plt.plot(piano_data)
plt.title('Piano Wave')
plt.xlabel('Time')
plt.ylabel('Amplitude')

plt.subplot(2,1,2)
plt.plot(trumpet_data)
plt.title('Trumpet Wave')
plt.xlabel('Time')
plt.ylabel('Amplitude')

plt.tight_layout()
plt.show()
```
* The graph produced compares time vs amplitude of the two instruments. 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/a195f448-e413-475a-bbbe-1b086d5ee6bd)

* Now we use this data and feeds this through the FFT function in order to calculate the frequency array of each instrument. 

``` python 
# compute the Fourier transform
fftpiano = fft(piano_data)
ffttrumpet = fft(trumpet_data)

# convert the output from fft to a frequency spectrum
n = len(piano_data)
power = abs(fftpiano)
TMAX = (len(piano_data)) / 44100
ft = 1/TMAX
freq = np.arange(int(n/2)) * df

n = len(trumpet_data)
power = abs(ffttrumpet)
TMAX = (len(trumpet_data)) / 44100
ft = 1/TMAX
freq = np.arange(int(n/2)) * df

# plot power vs frequency

plt.subplot(2,1,1)
plt.plot(freq, np.abs(fftpiano[0:n//2]), label = '')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.xlim(0,5000)
plt.title('Piano')
plt.grid()

plt.subplot(2,1,2)
plt.plot(freq, np.abs(ffttrumpet[0:n//2]), label = '')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.xlim(0,5000)
plt.title('Trumpet')
plt.tight_layout()
plt.grid()
plt.show()
``` 
* This code creates a plot that shows the frequency of the instrument vs. the power. The spikes in the graph are where there is the highest amplitude of the instrument. 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/1d6b8569-c30d-4f26-97d7-a9870820b867)

**Questions**
1. Discuss what one can conclude about the sound of the trumpet and piano based on their frequency spectra.
* The sound of the trumpet and piano reveal differences in their harmonic spectrum. The piano has a lower harmonic spectrum, while the trumpet has a higher and more rigid spectrum. 

2. Both instruments are playing the same musical note. From your Fourier transform results, calculate what note they were playing. (Hint: the musical note middle C has a frequency of 261 Hz.
* Based on the Fourier transform, the note that the piano and trumpet are playing is middle C. 