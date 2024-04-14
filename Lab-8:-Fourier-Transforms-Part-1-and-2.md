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

# Part 2 
## The Inverse Fourier Transform 
* In this section, we are going to take the FFT, and then the ifft of the summed cosine wave that is in part 1. To do so we need to use the code:
``` python 
Y = fft(sumwave)
ynew = ifft(Y)
```
* We are going to plot both waves (ynew and sumwave) and then compare them. Ynew is the inverse fft, and the original wave is the sum of all three cosine waves. The code we need to do so:
``` python 
Y = fft(sumwave)
ynew = ifft(Y)

plt.plot(t,sumwave, label = 'Original', linestyle = '-')
plt.plot(t,ynew, 'ko' , label = 'Recreated' )
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')
plt.legend()
plt.grid()
plt.show()
``` 
* This creates a graph that shows both waves:
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/a5d2ee1b-8446-49c8-a897-76ac2d8f4279)

## Filter Out Noise From An Audio Signal 
* In this section we need to make a function that is going to take the input wave, and then return the clean function. To start we create a sine or cosine wave, with frequency 1 Hz, and then two additional cosine functions with frequencies 10 and 15 times greater and a amplitude that is 10 and 15 times lower. 
* Our input signal can be described as:
``` python 
t = np.linspace(0,10,1000)
input_signal = np.cos(2* np.pi * t ) + 0.1 * np.cos(20 * np.pi * t ) + 0.15 * np.cos(30 * np.pi * t )

# plot the input signal
plt.plot(t,input_signal)
plt.xlabel('Time')
plt.xlim(0,4)
plt.ylabel('Amplitude')
plt.ylim(-1,1)
plt.title('Input Signal')
plt.grid()
``` 
* This creates the plot of the input signal:
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/1a982582-f21f-4b47-b496-7c8e7eceeb33)

* The code that is going to clean the signal, take the FFT, and then the ifft of the filtered wave is: 
``` python
def filter_noise(y,fmax=10):
  # take the fft
  Y = np.fft.rfft(y)
  n= len(t)

  TMAX = (t[1] - t[0]) * (n-1)
  df = 1/TMAX
  frequency = np.arange(int(n/2+1))* df
  # filter noise - any frequencies above fmax
  Yfiltered = Y.copy()
  Yfiltered[frequency >= fmax] = 0


   # take the ifft of the filtered wave
  yfiltered = np.fft.irfft(Yfiltered)
  # return results
  return yfiltered

plt.plot(t, input_signal, label='Original Signal')
plt.plot(t, filter_noise(input_signal), label='Cleaned Signal')
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')
plt.title('Fournier Components of Original vs Cleaned Signal')
plt.xlim(0,4)
plt.ylim(-1,1)
plt.legend()
plt.grid()
plt.show()
``` 
* The plot created is the Fourier Components of the Original sumwave we created and the cleaned signal. 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/23aa166c-86fc-4877-ab43-ee5868e61d30)


## Read In Wave File and Analyze It 
* In this final section, we are going to explore 4 instruments that are playing the not C4, and then compare them. 
* The files are downloaded and read in by: 
``` python 
from IPython.display import Audio,display
url_trumpet='https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav'
url_violin='https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav'
url_flute='https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav'
url_piano='https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav'

Audio(url=url_trumpet)
Audio(url=url_violin)
Audio(url=url_flute)
Audio(url=url_piano)

!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav -O pianoC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav -O trumpetC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav -O violinC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav -O fluteC4.wav
```
* After reading in all of the instruments, and playing their sounds, we need to create a plot that compares all 4 of the audio files, and the FFT of each instrument. The following code creates the graph:
``` python 
plt.figure(figsize=(10, 10))

# The first 4 graphs on the left side, are the time vs the signal for each instrument.

plt.subplot(4, 2, 1)
plt.plot(time_piano, signal_piano)
plt.title('Piano Signal')
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')

plt.subplot(4, 2, 3)
plt.plot(time_trumpet, signal_trumpet)
plt.title('Trumpet Signal')
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')

plt.subplot(4, 2, 5)
plt.plot(time_violin, signal_violin)
plt.title('Violin Signal')
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')

plt.subplot(4, 2, 7)
plt.plot(time_flute, signal_flute)
plt.title('Flute Signal')
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')

# The plots on the right hand side are going to be the fft of each instrument
plt.subplot(4, 2, 2)
plt.plot(frequency_piano[:len(fft_piano)//2], np.abs(fft_piano[:len(fft_piano)//2]))
plt.title('Piano FFT Spectrum')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')

plt.subplot(4, 2, 4)
plt.plot(frequency_trumpet[:len(fft_trumpet)//2], np.abs(fft_trumpet[:len(fft_trumpet)//2]))
plt.title('Trumpet FFT Spectrum')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')

plt.subplot(4, 2, 6)
plt.plot(frequency_violin[:len(fft_violin)//2], np.abs(fft_violin[:len(fft_violin)//2]))
plt.title('Violin FFT Spectrum')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')

plt.subplot(4, 2, 8)
plt.plot(frequency_flute[:len(fft_flute)//2], np.abs(fft_flute[:len(fft_flute)//2]))
plt.title('Flute FFT Spectrum')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')

plt.tight_layout()
plt.show()
``` 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/3234b1c4-3bee-4502-9340-fad39761324d)



