# Ed (Hyeonggeon) Kim

[Bio](/) · [Research](/Research.html) · [Projects](/Projects.html) · [Experience](/Experience.html)

**Optical Systems & Computational Imaging**

I’m a PhD candidate in Applied Science & Technology at UC Berkeley,
where I work in Prof. Na Ji’s lab. I design and build optical microscopes
and develop algorithms to measure and correct the aberrations that blur
their images.

## Selected Projects

### Optical Design of a FACED Confocal Microscope

*Ongoing · Zemax OpticStudio, MATLAB, Autodesk Inventor*

I designed the excitation and detection paths of a high-speed confocal
microscope for voltage imaging. I optimized the relay optics to keep the
beam stable at the objective pupil during scanning, then translated
the optical layout into a mechanical assembly. My Zemax ray-tracing
model and an independent MATLAB model both predicted a focal spot
spacing of 0.76 µm.

### Parallel Aberration Measurement for Widefield Microscopy

*First-author research · Adaptive optics, fluorescence microscopy, MATLAB*

Optical aberrations can vary across a single image. I developed PFAM
to measure them at 125 locations in the field of view simultaneously.
I also integrated structured illumination to extend the method to
brain slices and the living mouse cortex.

[Preprint](https://doi.org/10.1101/2025.10.11.681535) · [Code](https://github.com/hyeonggeonkim/PFAM)

### Computational Aberration Correction from a Single Image

*Computational imaging · Fourier optics, neural representations*

This project estimates both the underlying image and the optical blur
from a single aberrated image. A coordinate-based neural network
represents the object, while 12 Zernike coefficients describe the
pupil aberration in the image formation model.

[Code and notebook](https://github.com/hyeonggeonkim/Computational-aberration-correction-using-physics-integrated-neural-representation)

### Compact Silicon Waveguide Taper Design

*Silicon photonics · Lumerical EME, particle swarm optimization*

I compared linear, exponential, and sinusoidal tapers for coupling a
10 µm silicon waveguide to a 0.5 µm waveguide. The optimized 15 µm
sinusoidal taper reached approximately 97% simulated transmission
at a wavelength of 1.55 µm.

[Design and simulation results](https://github.com/hyeonggeonkim/FDTD_waveguide_taper_design)

## Selected Publication

**Modal focal adaptive optics for Bessel-focus two-photon fluorescence microscopy**  
H. Kim et al. · Optics Express 33, 680–693 (2025)
