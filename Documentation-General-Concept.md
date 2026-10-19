# APANTIAS

The apantias software package performs a raw data analysis of a frame based pixel detector, which provides signals for each of 64x64 pixels (in analogue digital units, ADU) in discrete time steps. The time step corresponds to one frame and reflects the collection and storage of signal charges within each pixel of the **DEPFET** detector. At those Detectors, the signal is cleared within the readout process, done in a rolling shutter mode (with one row of 64 pixels read out in parallel) and one discreate time step equals the interval between two readouts. In the case of **RNDR-DEPFETs**, one signal is read out several times in order to reduce the noise by averaging the readings. The apantias software is able to analyze data with only one repetition as well as multiple repetition. 

## Pre Calibration
### Aquiring Raw Data
The raw data is provided in a frame format with 67 entries per line corresponding to 64 16bit (unsinged int 16 bit) values of the signals of 64 pixels and followed by one frame/line key and two count values. One frame with just one reading thus has a format of 64x67 16 bit values. This format is modified by performing several readings (NRep) to (NRep*64)x67 16 bit values, i.o.w. the raw data format of a frame is stretched compared to its physical shape. The data is saved as a .bin file in uint16 format.
A helper function inside apantias converts the .bin file to a numpy array of shape (frames, row_idx, nrep, col_idx).

_TBD: The readout script will be modified to save the data in a structured format. Right now there is a helper function that converts the .bin file to numpy arrays (saved in a h5 file). The key bits in there will become unnecessary and compression can reduce the memory footprint even further._

### Offset Correction
Before a common mode(CMD) correction is feasible, a offset correction of raw data is done, which considers the physical difference between each pixel. This is achieved by taking the median of the signals of each pixel within several raw data frames (usually all available frames). This way, an offset is assigned to each pixel and subtracted from the raw data value.
The offset is per pixel, of shape (row_idx, col_idx): the median is taken over
frames and repetitions, so it broadcast-subtracts into the 4D frame array
`(frames, row_idx, nrep, col_idx)` as `(1, row_idx, 1, col_idx)`.

_TBD: Difference of Mean and Median in calculating the Offset. Also whether some "bad" frames or pixel should already be excluded in this step. Right now nothing is excluded so the median is used since its more robust regarding outliers._

### Common Mode Correction
The common mode is a contant offset for a single readout. Since one row is read at a time, a CMD-correction must be performed for 64 values of one row.
The standard algorithm for this is to compute the median for a single readout and subtract this value from the 64 signal values. This assumes, that the constant offset is the "floor" of this row. And when subtracted the floor sits at zero and the signals are clearly visible. This fails as soon as the majority of the pixels hold signal charges. In this case the computed median would not work anymore.



The Offset - CMD - Offset corrected data are furhter processed by determining the noise (Std. Dev of readings of several frames) of each pixel or by averaging the readings according to the numner of repetitions (NReps). This reduces the raw data frame to a frame with a similar shape than the physical sensor. The averaged readings are subsequently as well used for noise determination. Those pre calibration data can be recorded once and applied on subsequent recorded data.

After the acquired data are reduced to a pyhsical shape of frames (one reading per pixel) the noise values are applied as threshold (usually 3 or 5 sigma) to identify hits for each pixel. Hits of adjacent pixels are clustered to events. Thus every event consists of:
* NSignals: The number of clustered pixels (intager)
* Signal: The sum of signals of all involved pixels (float)
* X [NSignals]: X coordinates of involved pixels (array of intagers)
* Y [NSignals]: Y coordinates of involved pixels (array of intagers)
* Signals [NSignals]: The signals of involved pixels (array of floats)
* Frame: The index of the frame to derive timing (intager)
* Flag: Predefined flags of events (e.g. due to misfits, non-expected patterns)
* Slope [NSignals]: In case of RNDRs the slope of a linear fit on readings vs. repetitions

### Major results
Offset map, Noise map, CMD, EventTree, RawData Spectrum

## Calibration 
The calibration translates abritrary units of the ADC to one reference, of a calibration source (like 55Fe, or an LED). The calibration is usually done in eV (referencing to the energy of detected particles) or in the number of electrons and holes (the pyhsically collected signal). The calibration is done pixel wise by collecting singals for each pixel, fitting the peak and assuming a proper linearity to correlate the peak in ADU to a calibrated signals in electrons or eV. This gain or yield equals a direct proportional factor and thus assumes a proper offset correction and linearity.

In case RNDR of Double gaussian fit to be calibrated on signal of discrete number of electrons (one and two)

The event Tree is translated to calibrated signals by...

### Major results
Gainmap

## Post Calibration 