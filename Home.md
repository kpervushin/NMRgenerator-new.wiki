#Web based generation and share of NMR experiments: NMRgenerator

##What is NMRgenerator
---
NMRgenerator, is a self-contained XML formatted database of NMR experiments located outside of an NMR spectrometer. Under ‘self-contained’ it is understood that the database contains not only all files (called components) needed to perform an NMR experiment such as setup macro, pulse programs, composite pulse decoupling schemes, wave forms, calibration tables and descriptions of individual NMR spectrometers and samples, but, in addition, all algorithms and programs needed to evaluate and render a particular experiment for a particular spectrometer using a specified sample.

Currently, a rich client-side/server-side architecture is adopted. This consists of a client application run on the local computer (which, therefore, should be downloaded and installed locally) and a server-side database for data exchange and documentation.

The client application can be run on a computer controlling the NMR spectrometer. At the NMR spectrometer side NMRgenerator interacts with the TopSpin program (Biospin AG, Bruker) via a macro file.

![Interactions](https://dl.dropboxusercontent.com/u/14643532/NMRplus/f1.png)