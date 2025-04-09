# APANTIAS

The apantias software package performs a raw data analysis of a frame based pixel detector, which provides signals for each of 64x64 pixels (in analogue digital units, ADU) in discrete time steps. The time step corresponds to one frame and reflects the collection and storage of signal charges within each pixel of the **DEPFET** detector. At those Detectors, the signal is cleared within the readout process, done in a rolling shutter mode (with one row of 64 pixels read out in parallel) and one discreate time step equals the interval between two readouts. In the case of **RNDR-DEPFETs**, one signal is read out several times in order to reduce the noise by averaging the readings. The apantias software is able to analyze data with only one repetition as well as multiple repetition. 

## Pre Calibration
The raw data are provided in a frame format with 66 entries per line corresponding to 64 16bit values of the signals of 64 pixels and followed by one line key and one frame key. One frame with just one reading thus has a format of 64x66 16 bit values. This format is modified by performing several readings (NRep) to (NRep*64)x66 16 bit values, i.o.w. the raw data format of a frame is stretched compared to its physical shape. 

Before the common mode(CMD) correction is feasible, a offset correction of raw data needs to be done, which considers the physical difference between each pixel. This is achieved by averaging (or taking a mean value of Gaussian fit) the signals of each pixel within several raw data frames. This way, an offset is assigned to each pixel and subtracted from the raw data value. The CMD correction takes into account the difference between each reading of the sensor (the difference w.r.t. time) and thus has to be done for each reading, regardless the repetitions. TBD: Difference of Mean and Median in one row of 64 pixels read out in parallel, assumption of less than half pixels with signals

Averaging of NReps and second offset correction

Event filtering and clustering. Event Tree structure

Pre calibration data can be recorded once and applied on subsequent measurement data 

### Major results
Offset map, Noise map, CMD 

## Calibration 
Pixel wise signals to Spectra

Double gaussian fit to be calibrated on signal of discrete number of electrons (one and two)

### Major results
Gainmap

## Post Calibration 