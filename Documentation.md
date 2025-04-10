# APANTIAS

The apantias software package performs a raw data analysis of a frame based pixel detector, which provides signals for each of 64x64 pixels (in analogue digital units, ADU) in discrete time steps. The time step corresponds to one frame and reflects the collection and storage of signal charges within each pixel of the **DEPFET** detector. At those Detectors, the signal is cleared within the readout process, done in a rolling shutter mode (with one row of 64 pixels read out in parallel) and one discreate time step equals the interval between two readouts. In the case of **RNDR-DEPFETs**, one signal is read out several times in order to reduce the noise by averaging the readings. The apantias software is able to analyze data with only one repetition as well as multiple repetition. 

## Pre Calibration
The raw data are provided in a frame format with 66 entries per line corresponding to 64 16bit values of the signals of 64 pixels and followed by one line key and one frame key. One frame with just one reading thus has a format of 64x66 16 bit values. This format is modified by performing several readings (NRep) to (NRep*64)x66 16 bit values, i.o.w. the raw data format of a frame is stretched compared to its physical shape. 

Before the common mode(CMD) correction is feasible, a offset correction of raw data needs to be done, which considers the physical difference between each pixel. This is achieved by averaging (or taking a mean value of Gaussian fit) the signals of each pixel within several raw data frames. This way, an offset is assigned to each pixel and subtracted from the raw data value. The CMD correction takes into account the difference between each reading of the sensor (the difference w.r.t. time) and thus has to be done for each reading, regardless the repetitions. TBD: Difference of Mean and Median in one row of 64 pixels read out in parallel, assumption of less than half pixels with signals

The Offset - CMD - Offset corrected data are whether furhter processed by determining the noise (Std. Dev of readings of several frames) of each pixel or by averaging the readings according to the numner of repetitions (NReps). This reduces the raw data frame to a frame with a similar shape than the physical sensor. The averaged readings are subsequently as well used for noise determination. Those pre calibration data can be recorded once and applied on subsequent recorded data.

After the acquired data are reduced to a pyhsical shape of frames (one reading per pixel) the noise values are applied as threshold (usually 3 or 5 sigma) to identify hits for each pixel. Hits of adjacent pixels are clustered to events. Thus every event consists of:
* NSignals: The number of clustered pixels (intager)
* Signal: The sum of signals of all involved pixels (foat)
* X [NSignals]: X coordinates of involved pixels (array of intagers)
* Y [NSignals]: Y coordinates of involved pixels (array of intagers)
* Signals [NSignals]: The signals of involved pixels (array of floats)
* Frame: The index of the frame to derive timing (intager)
* Flag: Predefined flags of events (e.g. due to misfits, non-expected patterns)
* Slope [NSignals]: In case of RNDRs the slope of a linear fit on readings vs. repetitions

### Major results
Offset map, Noise map, CMD, EventTree, RawData Spectrum

## Calibration 
Pixel wise signals to Spectra

Double gaussian fit to be calibrated on signal of discrete number of electrons (one and two)

### Major results
Gainmap

## Post Calibration 