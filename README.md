# 🎄 Seismic Christmas Tree

A Christmas tree "buried" in folded soil layers, imaged as a **synthetic seismic section** with Python.

![Synthetic seismic section](seismic_tree.png)

## 📡 The idea

Seismic reflection sends waves into the ground and records the echoes. Echoes are produced where **acoustic impedance** changes, so a buried object with a different impedance shows up in the section.

## 🧮 The math

The recipe: **impedance → reflectivity → convolution with a wavelet → noise**.

### 1. Acoustic impedance

$$Z = \rho V$$

| Symbol | Meaning | Unit (SI) |
|---|---|---|
| $Z$ | acoustic impedance | kg m⁻² s⁻¹ |
| $\rho$ | rock density | kg m⁻³ |
| $V$ | P-wave velocity | m s⁻¹ |

In this toy model $Z$ is assigned directly, in relative units: soil layers 2.0 ± 0.12, tree and trunk 3.4, ornaments 1.5.

### 2. Folded layers

$$\delta(x) = 0.025\sin(2.5x) + 0.012\sin(7x+1)$$

$$k = \left\lfloor \frac{t + \delta(x)}{\Delta} \right\rfloor \bmod 25, \qquad Z(x,t) = 2.0 + c_k$$

| Symbol | Meaning |
|---|---|
| $x$ | normalized horizontal position, from -1 to 1 |
| $t$ | two-way time (s) |
| $\delta(x)$ | time shift that bends the layers |
| $\Delta$ | layer thickness, 0.05 s |
| $k$ | layer index (25 values, repeated cyclically) |
| $c_k$ | random impedance variation of layer $k$, between -0.12 and 0.12 |

The two sines have different wavelengths, so the folds look less regular. The tree and ornaments are then stamped over these layers.

### 3. Reflection coefficient

$$R_i = \frac{Z_i - Z_{i-1}}{Z_i + Z_{i-1}}$$

| Symbol | Meaning |
|---|---|
| $R_i$ | reflection coefficient at time sample $i$ (normal incidence) |
| $Z_{i-1}$ | impedance just above the interface |
| $Z_i$ | impedance just below the interface |

The sign gives the polarity and the size gives the strength:

| Interface (top to bottom) | $R$ |
|---|---|
| Soil (2.0) → tree (3.4) | about +0.26 |
| Tree (3.4) → ornament (1.5) | about -0.39 |
| Soil → soil | at most about 0.06 in size |

That is why the tree and ornaments stand out from the soil.

### 4. Ricker wavelet

$$w(t) = \left(1 - 2\pi^2 f^2 t^2\right) e^{-\pi^2 f^2 t^2}$$

| Symbol | Meaning |
|---|---|
| $w(t)$ | source pulse amplitude |
| $t$ | time from the center of the pulse (s), about -0.05 to 0.05 |
| $f$ | peak frequency, 30 Hz |
| $\pi$ | pi |

It has a central peak of 1 at $t = 0$, crosses zero near ±7.5 ms and has two side lobes of about -0.45 near ±13 ms.

### 5. Convolutional model

$$s_i = \sum_{j} w_j R_{i-j} + n_i$$

| Symbol | Meaning |
|---|---|
| $s_i$ | recorded amplitude at time sample $i$ |
| $w_j$ | wavelet sample $j$ |
| $R_{i-j}$ | reflectivity $j$ samples earlier |
| $n_i$ | Gaussian noise, zero mean, standard deviation 0.012 |

In words: every reflector leaves a copy of the wavelet, scaled by its $R$. Overlapping copies add up.

## 🔍 Reading the section

- **Polarity:** in the gray image, white is positive amplitude and black is negative. In the animation, red is positive and blue is negative.
- **Side lobes:** each reflector has a central peak flanked by two weaker lobes of opposite sign, the shape of the Ricker wavelet.
- **Trunk sides:** they are invisible because each trace is computed independently, so vertical edges produce no reflection.

## ⚙️ Grid

401 traces × 601 time samples, sampled every 2 ms (0 to 1.2 s of two-way time).

## ▶️ How to run

    pip install numpy matplotlib pillow
    python christmas_tree.py

## 🎬 Animation

![Animation](seismic_tree.gif)

## ⚠️ Limitations

This is an educational model: no wave propagation, migration, diffractions, multiples or attenuation.

## 📚 References

**Seismic theory**

- Goupillaud, P. L. (1961). An approach to inverse filtering of near-surface layer effects from seismic records. *Geophysics*, 26(6), 754–760. https://doi.org/10.1190/1.1438951
- Ricker, N. (1953). The form and laws of propagation of seismic wavelets. *Geophysics*, 18(1), 10–40. https://doi.org/10.1190/1.1437843
- Robinson, E. A., & Treitel, S. *Digital Imaging and Deconvolution: The ABCs of Seismic Exploration and Processing*. SEG. https://doi.org/10.1190/1.9781560801610
- Sengbush, R. L., Lawrence, P. L., & McDonal, F. J. (1961). Interpretation of synthetic seismograms. *Geophysics*, 26(2), 138–157. https://doi.org/10.1190/1.1438851
- Sheriff, R. E., & Geldart, L. P. (1995). *Exploration Seismology* (2nd ed.). Cambridge University Press. https://doi.org/10.1017/CBO9781139168359
- Wang, Y. (2015). Frequencies of the Ricker wavelet. *Geophysics*, 80(2), A31–A37. https://doi.org/10.1190/geo2014-0441.1
- Yilmaz, Ö. (2001). *Seismic Data Analysis*. SEG. https://doi.org/10.1190/1.9781560801580

**Software**

- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362. https://doi.org/10.1038/s41586-020-2649-2
- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

## 💡 A note

This code was made just out of curiosity, as an end-of-year bit of fun. It can certainly be improved, and suggestions are welcome!

---

### 🎅 Merry Christmas and a Happy New Year! ✨
