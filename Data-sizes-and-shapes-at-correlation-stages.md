# Data sizes and shapes

## Input sizes

The input data size is specified per antenna. We will assume at all stages throughout that we have
two polarisations.

Parameters:

* B = number of bits used to sample the data
* P = number of polarisations = 2
* W = bandwidth in Hz
* S = number of time samples in 1 second
* D = data rate in bits per second

We also assume that data are tightly packed within bytes.

So the number of samples S in 1 second of data:

S = 2 x W x P

and D = S x B

This is for real-sampled data. However, S and D as a pair doesn't change if the data is complex-sampled, but the factor of two moves.

S = W x P

D = S x 2 x B

We change our parameters then:

* SR = real-sampled number of samples in 1 second
* DR = data rate of real-samples in bits per second
* SC = complex-sampled number of samples in 1 second
* DC = data rate of complex-samples in bits per second

## Input shape

In the code, a separate data stream is assumed per antenna.

There is 1 sample per instant. Each sample is made up of B bits of real-sampled data (or 2 x B bits for complex-sampled data) for one polarisation, followed by the same number of bits for the other polarisation.

[ = start of stream, .., = each two character set is 1 bit, A = A-polarisation, B = B-polarisation, 1 = instant 1, 2 = instant 2, | = byte boundary

Assuming 2 bit data, complex-sampled, 2 polarisations:

[A1,A1,A1,A1,B1,B1,B1,B1,|A2,A2,A2,A2,B2,B2,B2,B2,| etc

## Unpacked sizes

The input data is unpacked into complex numbers, with one complex number per polarisation per antenna per instant. At this point, it doesn't matter whether the data is real- or complex-sampled, because the size is identical here (it will matter later though).

We start to consider sub-integrations now. A sub-integration is some number of samples which will be all dealt with at one time in the correlator.

* N = the number of antennas in the array
* M = number of samples in one sub-integration
* D = amount of data in one sub-integration
* C = the size of a complex number

The amount of data in one sub-integration is:

D = N * P * M * C

This is related to "time" by the number of samples per second as defined before.

* T = the amount of time represented by a sub-integration

T = M / S

## Unpacking Parallelisation

The unpacking of the input data is done with the parameters:

* NB = number of blocks of parallelisation
* NT = number of threads in a single block

The number of threads NT is usually set to 512 (give a reason). The number of blocks is thus calculated to be:

NB = (M / P) / NT

This is because the unpacking kernel unpacks both polarisations in a single call. Each antenna must be unpacked independently; there must be N calls to the unpacking kernel.

## Unpacking shape

After unpacking, the data is formatted with the first polarisation of a single sub-integration, followed by the second polarisation, and then repeated for each antenna.

[ = start of memory, ..., = each three character set is 1 complex number, A = A-polarisation, B = B-polarisation, 1 = instant 1, 2 = instant 2, a is antenna 1, b is antenna 2

[A1a,A2a,A3a,A4a,B1a,B2a,B3a,B4a,A1b,A2b,A3b,A4b,B1b,B2b,B3b,B4b

## Fringe rotation sizes

The fringe rotation is done in place, so the size of the data, and its shape, does not chanige.

The fringe rotation requires the phase rotations required per antenna, per sample, per FFT. The fringe rotation starts with an initial phase shift at the start of the FFT window (sample 0), and then adds an incremental phase for each subsequent sample; this requires only two parameters:

* P0 = the phase shift at sample 0
* PI = the increment in the phase for each subsequent sample

These values are stored as floats.

* F = the size of a float number

We do the fringe rotation for every FFT we will need to do.

* NF = the number of FFTs required for the sub-integration

Thus, the size of the fringe rotation array is:

FA = N x NF x 2 x F

## Fringe rotation parallelisation

Assuming that we run the same number of threads per block as before (NT), the parallelisation is done with:

* NBx = number of blocks required to run one FFT
* NBy = number of blocks of (NBx x NT) required to run all the FFTs = NF
* NBz = number of blocks of (NBy x (NBx x NT)) required to do all antennas = N

The NBx number will depend on how many points are required per FFT.

* NP = number of points required per FFT

Thus NBx = NP / NT

## Fringe rotation shape

The shape of the fringe rotation array is:

[ = start of memory, ..., = each three character set is 1 float number, 1 = FFT 1, 2 = FFT 2, a = antenna 1, b = antenna 2, x = P0 value, y = P1 value

[a1x,a1y,a2x,a2y,a3x,a3y,a4x,a4y,b1x,b1y,b2x,b2y,b3x,b3y,b4x,b4y,

## FFT size

The FFT operates on the unpacked data shape. Each FFT requires NP samples and outputs the same number of points (complex-to-complex).

Thus, the size of the output array of the FFT call is the same as the input array.

## FFT parallelisation

The parallelisation is handled by the efficient cuFFT library. The "plan" is made to do 2 * N * NF FFTs of NP points, and then executed.

## FFT shape

The input shape is as for the unpacking:

[ = start of memory, ..., = each three character set is 1 complex number, A = A-polarisation, B = B-polarisation, 1 = instant 1, 2 = instant 2, a is antenna 1, b is antenna 2

[A1a,A2a,A3a,A4a,B1a,B2a,B3a,B4a,A1b,A2b,A3b,A4b,B1b,B2b,B3b,B4b

Clearly, NP needs to evenly divide into M, so that all A?a / B?a / A?b / B?b data is consumed in an integer number of FFTs. The output size is the same and the shape is the same as well, except instead of (1 = instant 1, 2 = instant 2), the output array has (1 = channel 1, 2 = channel 2).

