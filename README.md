# 🎄 Seismic Christmas Tree

A Christmas tree "buried" in folded soil layers, imaged as a **synthetic seismic section** with Python.

![Synthetic seismic section](seismic_tree.png)

## 📡 The idea

Seismic reflection sends waves into the ground and records the echoes. Echoes are produced where **acoustic impedance** changes, so a buried object with a different impedance shows up in the section.

## 🧮 The math

**1. Acoustic impedance** is density times wave velocity:

$$Z = \rho V$$

Here $Z$ is assigned directly, in relative units:

| Body | Impedance |
|---|---|
| Soil layers | 2.0 ± 0.12 |
| Tree and trunk | 3.4 |
| Ornaments | 1.5 |

**2. Folded layers.** Each layer is 0.05 s thick (the 25 values repeat cyclically) and is shifted by:

$$\delta(x) = 0.025\sin(2.5x) + 0.012\sin(7x+1), \quad x \in [-1, 1]$$

**3. Reflection coefficient** (normal incidence):

$$R_i = \frac{Z_i - Z_{i-1}}{Z_i + Z_{i-1}}$$

For soil with $Z = 2.0$ over the tree, $R = (3.4-2.0)/(3.4+2.0) \approx +0.26$.

**4. Ricker wavelet**, the source pulse, with peak frequency $f = 30$ Hz:

$$w(t) = \left(1 - 2\pi^2 f^2 t^2\right) e^{-\pi^2 f^2 t^2}$$

**5. Convolutional model.** Each trace is the reflectivity convolved with the wavelet, plus Gaussian noise $n(t)$ (standard deviation 0.012):

$$s(t) = w(t) * R(t) + n(t)$$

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

- Ricker, N. (1953). The form and laws of propagation of seismic wavelets. *Geophysics*, 18(1), 10–40. https://doi.org/10.1190/1.1437843
- Wang, Y. (2015). Frequencies of the Ricker wavelet. *Geophysics*, 80(2), A31–A37. https://doi.org/10.1190/geo2014-0441.1
- Yilmaz, Ö. (2001). *Seismic Data Analysis*. Society of Exploration Geophysicists. https://doi.org/10.1190/1.9781560801580
- Sheriff, R. E., & Geldart, L. P. (1995). *Exploration Seismology* (2nd ed.). Cambridge University Press.

## 💡 A note

This code was made just out of curiosity, as an end-of-year bit of fun. It can certainly be improved, and suggestions are welcome!

---

### 🎅 Merry Christmas and a Happy New Year! ✨
