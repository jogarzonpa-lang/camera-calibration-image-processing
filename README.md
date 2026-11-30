# Calibración de cámara y transformaciones geométricas y de intensidad en imágenes

Estudio experimental del flujo básico de procesamiento en visión por computador: desde la estimación de los parámetros intrínsecos de una cámara real hasta la segmentación de objetos por color, pasando por transformaciones fotométricas y geométricas.

---

## Pregunta de investigación

¿Cómo afectan la calibración de la cámara, las transformaciones de intensidad y las transformaciones geométricas a la información que se puede extraer de una imagen? ¿Qué tan bien se pueden segmentar objetos reales usando solo el color?

## Metodología

1. **Calibración de cámara (modelo pinhole + distorsión radial/tangencial)**
   - Captura de 24 imágenes de un tablero de ajedrez de 7×10 esquinas internas con la cámara de un celular.
   - Detección y refinamiento subpíxel de esquinas (`findChessboardCorners`, `cornerSubPix`).
   - Estimación de la matriz intrínseca **K** y de los coeficientes de distorsión con `calibrateCamera`, y corrección de la distorsión.
2. **Transformaciones de intensidad a nivel de píxel**: brillo, contraste, corrección gamma y operaciones aritméticas (suma, resta, multiplicación y división) entre la misma escena de día y de noche.
3. **Transformaciones geométricas en coordenadas homogéneas**: composición de matrices 3×3 de traslación, rotación y escala, aplicadas con `warpPerspective` para generar una secuencia animada (GIF).
4. **Distribución de intensidades**: histogramas, función de distribución acumulada (CDF) y ecualización de histograma en condiciones de buena y poca luz.
5. **Segmentación por color**: espacios HSV y LAB, una máscara de región de interés (la mesa), operaciones morfológicas y análisis de contornos para detectar y medir objetos de distintos colores.

## Resultados principales

| Resultado | Valor |
|---|---|
| Error RMS de reproyección | **≈ 0.28 px** |
| Distancias focales (fx, fy) | 280.4 / 281.6 px (píxeles prácticamente cuadrados) |
| Distorsión dominante | Radial tipo barril, corregida con éxito |

- La ecualización de histograma recupera detalle en las zonas oscuras de la escena nocturna, aunque aumenta el ruido.
- La máscara de la mesa reduce de forma notable los falsos positivos en la segmentación por color.

El análisis completo (teoría, metodología y discusión) está en [`Documentacion/informe_tecnico.md`](Documentacion/informe_tecnico.md) y en el reporte web [`index.html`](index.html).

## Estructura

```
├── calibracion_y_procesamiento_imagenes.ipynb   # notebook principal y reproducible
├── requirements.txt
├── index.html                                   # reporte web del estudio
├── Dataset/
│   ├── Tablero/        # imágenes para la calibración
│   ├── Fachada/        # escena de día y de noche
│   ├── paisaje.jpg     # transformaciones geométricas
│   └── escritorio.jpg  # segmentación por color
├── Resultados/         # figuras y salidas de cada experimento
└── Documentacion/      # informe técnico (MD y PDF)
```

## Cómo ejecutarlo

```bash
python -m pip install -r requirements.txt
jupyter notebook calibracion_y_procesamiento_imagenes.ipynb
```

> El GIF de las transformaciones geométricas se guarda en `Resultados/transformaciones_geometricas/transformaciones.gif`.

**Tecnologías:** Python · OpenCV · NumPy · Matplotlib · Pillow

---

### Autoría

Proyecto desarrollado en equipo en la Universidad Nacional de Colombia, Sede Medellín, por **Jose Sebastián Garzón Parra**, Santiago Betancur Montoya, Reinaldo David López Narváez y Mónica Paola Vargas Tirado.
**Mi aporte principal:** el módulo de segmentación de objetos por color (HSV/LAB, máscaras y morfología).
