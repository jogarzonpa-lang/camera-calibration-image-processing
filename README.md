# Camera Calibration and Geometric & Photometric Image Transformations

An experimental study of the core computer-vision processing chain. It goes from estimating the intrinsic parameters of a real camera, through photometric and geometric transformations, to color-based object segmentation.

---

## Research question

How do camera calibration, intensity transformations and geometric transformations affect the information that can be extracted from an image? How well can real objects be segmented using color alone?

## Methodology

1. **Camera calibration (pinhole model + radial/tangential distortion)**
   - 24 images of a 7×10 inner-corner chessboard captured with a smartphone camera.
   - Corner detection with sub-pixel refinement (`findChessboardCorners`, `cornerSubPix`).
   - Estimation of the intrinsic matrix **K** and the distortion coefficients with `calibrateCamera`, followed by undistortion.
2. **Pixel-level intensity transformations**: brightness, contrast, gamma correction, and arithmetic operations (addition, subtraction, multiplication, division) between day and night captures of the same scene.
3. **Geometric transformations in homogeneous coordinates**: composed 3×3 translation, rotation and scaling matrices, applied with `warpPerspective` to produce an animated sequence (GIF).
4. **Intensity distribution analysis**: histograms, cumulative distribution function (CDF) and histogram equalization under good and poor lighting.
5. **Color segmentation**: HSV and LAB color spaces, a region-of-interest mask (the table), morphological operations and contour analysis to detect and measure objects of different colors.

## Key results

| Result | Value |
|---|---|
| RMS reprojection error | **≈ 0.28 px** |
| Focal lengths (fx, fy) | 280.4 / 281.6 px (nearly square pixels) |
| Dominant distortion | Radial barrel distortion, successfully corrected |

- Histogram equalization recovers detail in the dark regions of the night scene, at the cost of more noise.
- The table mask greatly reduces false positives in color segmentation.

The full analysis (theory, methodology and discussion) is in [`Documentacion/informe_tecnico.md`](Documentacion/informe_tecnico.md) and in the web report [`index.html`](https://jogarzonpa-lang.github.io/camera-calibration-image-processing/) (both in Spanish).

## Project structure

```
├── calibracion_y_procesamiento_imagenes.ipynb   # main, reproducible notebook
├── requirements.txt
├── index.html                                   # web report
├── Dataset/
│   ├── Tablero/        # chessboard images for calibration
│   ├── Fachada/        # day and night scene
│   ├── paisaje.jpg     # geometric transformations
│   └── escritorio.jpg  # color segmentation
├── Resultados/         # figures and outputs of each experiment
└── Documentacion/      # technical report (MD and PDF)
```

## How to run

```bash
python -m pip install -r requirements.txt
jupyter notebook calibracion_y_procesamiento_imagenes.ipynb
```

> The geometric-transformation GIF is saved to `Resultados/transformaciones_geometricas/transformaciones.gif`.

**Tech stack:** Python · OpenCV · NumPy · Matplotlib · Pillow

---

### Authorship

Team project developed at Universidad Nacional de Colombia (Medellín) by **José Sebastián Garzón Parra**, Santiago Betancur Montoya, Reinaldo David López Narváez and Mónica Paola Vargas Tirado.
**My main contribution:** the color-based object segmentation module (HSV/LAB, masks and morphology).
