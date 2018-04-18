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

[ = start of stream, .. = each two character set is 1 bit, A = A-polarisation, B = B-polarisation, 1 = instant 1, 2 = instant 2, | = byte boundary

Assuming 2 bit data, complex-sampled, 2 polarisations:

[A1A1A1A1B1B1B1B1|A2A2A2A2B2B2B2B2| etc
