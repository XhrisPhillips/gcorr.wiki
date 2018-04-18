The current gxkernel assumes the following data layout:

### unpacked data

All samples for a subint for the first polarisation of a single antenna followed by the second polarisation, repeated for each antenna.

### channellised data

All channels for a subint for the first polarisation of a single antenna followed by the second polarisation, repeated for each antenna.

### correlated data

All channels for a subint for the first cross-product of a single baseline followed by the second, third and fourth, repeated for each baseline.  At the final stage these get accumulated into the first FFT worth of channels for each cross-product of each baseline.

