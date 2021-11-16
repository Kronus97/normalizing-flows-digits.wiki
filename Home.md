# Normalizing flows experiments with MNIST


Ideas/todos:

- conditioning on digits
- interpolate one-hot encodings to see if we get intermediate ”digits”
- conditioning on colors
- train until the loss plateaus... or use stopping criterion


For coloured MNIST:
- use the original image as a single channel (R,G,B)
- add some random epsilon for each channel (it might be the same as the dequantize function)
- use random int values for the associated colour channel, not just 0 and 1.

