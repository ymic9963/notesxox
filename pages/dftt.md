**Discrete Fourier Transform Tool**
- Using libsndfile
- To plot use [gnuplot](http://gnuplot.info/) or plplot?
    - [How to plot data by c program?](https://stackoverflow.com/questions/14311640/how-to-plot-data-by-c-program)
- [Carnegie Mellon University EE791 Lectures](https://course.ece.cmu.edu/~ee791/lectures/)
- [complex.h docs](https://en.cppreference.com/w/c/numeric/complex)

**Frequency bins**,
- Represent the frequencies at which the DFT samples the signal's spectrum.
- Bin frequencies, $f_{k} = \frac{kf_{s}}{N}$.
    - Sampling frequency $f_{s}$.
    - (Padded) Signal length $N$.
    - Bin index $k$.
- Bin spacing/resolution, $\Delta f = \frac{f_{s}}{N}$.
- Increasing $N$ with zero-padding we get higher frequency resolution.
- If not enough bins, frequency components leak onto the nearby bins.
- [StackOverflow Question about this](https://dsp.stackexchange.com/questions/59519/definition-of-the-dft-fft-bin-size)

## DFT
- Used [this guy's](https://batchloaf.wordpress.com/2013/12/07/simple-dft-in-c/) DFT implementation as an example to make mine.
    - Make sure to credit and explain method in docs.
    - Another [GeeksForGeeks](https://www.geeksforgeeks.org/discrete-fourier-transform-and-its-inverse-using-c/) source.

## FFT
- An algorithm to make the DFT happen faster.
- [(PDF) FFT Paper by Cooley and Tukey](..\assets\FFT-Cooley-Tukey.pdf)
- Sources,
    - [Fast Fourier Transform (FFT) and C Implementation Using the Octave GNU Tool](https://www.dsp-weimich.com/digital-signal-processing/fast-fourier-transform-fft-and-their-c-realizations-using-the-octave-gnu-tool/)
    - In assets [here](..\assets\fft-website).
- [FFTW](https://www.fftw.org/)
- To find the FFT bin, $X(k) = \frac{kf_{s}}{N_{FFT}}$.
    
### Steps
- Initial step is bit-reversal of the index positions,
    - Maybe should look into [Bluestein's algorithm](https://en.wikipedia.org/wiki/Chirp_Z-transform), [Rader's algorithm](https://en.wikipedia.org/wiki/Rader%27s_FFT_algorithm), or NTT.
    - [StackOverflow Question](https://stackoverflow.com/questions/31844446/gold-rader-bit-reversal-algorithm)
        - _[...] each sequence being made by multiplying the previous version by 2, and then repeating it with 1 added. Or looking at it another way: by repeating the previous sequence, interlaced with the values + n/2 (this more closely describes what happens in the algorithm)._
        - Did the first part of this answer, need to do the second one as well. But need to look into specific algorithms.
    - [GeeksForGeeks](https://www.geeksforgeeks.org/write-an-efficient-c-program-to-reverse-bits-of-a-number/)
    - [(PDF) A new superfast bit reversal algorithm - 2002](..\assets\A new superfast bit reversal algorithm 2002.pdf)
    - [(PDF) Fast bit-reversal algorithms - 1989](..\assets\Fast bit-reversal algorithms -1989.pdf)
    - [(PDF) Bit Reversal On Uniprocessors - 2001](..\assets\Bit Reversal On Uniprocessors - 2001.pdf)
    - [(PDF) DECIMATION IN TIME FOR VALUES OF N THAT ARE NOT A POWER OF 2](../assets\GeneralRadixFFT.pdf)

## Some sources
- [The Fundamentals of FFT-Based Signal Analysis and Measurement](https://www.sjsu.edu/people/burford.furman/docs/me120/FFT_tutorial_NI.pdf)
- [fftshift](https://uk.mathworks.com/help/matlab/ref/fftshift.html)
- [fft](https://uk.mathworks.com/help/matlab/ref/fft.html)
- [Online DFT calculator](https://engineering.icalculator.com/discrete-fourier-transform-calculator.html)
- [FFT Zero Padding](https://www.bitweenie.com/listings/fft-zero-padding/)
- [FFT Garden](https://github.com/diaxen/fft-garden)
- [Radix 2 FFT](https://riptutorial.com/algorithm/example/27088/radix-2-fft)
- [Example FFT in C](https://lloydrochester.com/post/c/example-fft/)
- [Appendix C. FFT Code Implementation](https://kstatelibraries.pressbooks.pub/dsp-basics/back-matter/appendix-c-fft-code-implementation/)