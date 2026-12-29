# 🎄 Seismic Christmas Tree

![Synthetic seismic section](seismic_tree.png)

A Christmas tree "buried" in soil layers, built with the convolutional model:
impedance → reflectivity → convolution with a Ricker wavelet (30 Hz) → noise.

This is a simplified synthetic model, with no migration, diffractions or multiples.

## How to run

    pip install numpy matplotlib pillow
    python christmas_tree.py

## Animation

![Animation](seismic_tree.gif)
