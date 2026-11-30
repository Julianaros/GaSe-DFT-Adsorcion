# Evaluación mediante DFT de la adsorción de Cr, Mn, Co y Ni sobre la monocapa GaSe

Trabajo de grado en modalidad de investigación para optar al título de Físico, Programa Académico de Física, Facultad de Ciencias Matemáticas y Naturales, Universidad Distrital Francisco José de Caldas (Bogotá, 2026).

**Autores:** Camilo Andrés Huertas Archila y Julián Armando Aros González
**Director:** Ph.D. Miguel Espitia Rico

Desarrollado en el semillero de investigación *Simulation of Physical Systems Using Multiscale Methods*, adscrito al Grupo de Estudio de Temas de la Física, la Estadística y la Matemática (GEFEM).

| Documento | PDF | Fuente |
|---|---|---|
| Trabajo de grado | [tesis/main.pdf](tesis/main.pdf) | [tesis/](tesis/) |
| Presentación de la sustentación | [presentacion/main.pdf](presentacion/main.pdf) | [presentacion/](presentacion/) |

## Resumen

Se estudian las propiedades estructurales, electrónicas y magnéticas de la monocapa de seleniuro de galio (GaSe) y su modificación por la adsorción de los metales de transición Cr, Mn, Co y Ni. Los cálculos son de primeros principios, con la Teoría del Funcional de la Densidad (DFT) en la aproximación GGA-PBE y correcciones de Van der Waals (DFT-D2), hechos con Quantum ESPRESSO 7.4.

* La monocapa prístina es estable, semiconductora de brecha indirecta (1.96 eV) y no magnética.
* El sitio de adsorción más estable para los cuatro metales es el top-selenio (T<sub>Se</sub>). La energía de adsorción se vuelve más negativa a lo largo de la serie 3*d*: de -1.160 eV (Cr) a -2.685 eV (Ni).
* La adsorción induce magnetización neta en todos los casos. Cr, Mn y Co llevan la monocapa a un régimen medio metálico; el Ni la convierte en un metal magnético.

## Estructura

* `tesis/`: documento principal (`main.tex`), un archivo por capítulo y anexo, bibliografía (`referencias.bib`) y figuras por capítulo.
* `presentacion/`: diapositivas en Beamer (`main.tex`, tema metropolis) con sus imágenes.

## Compilación

Requiere una distribución de LaTeX completa (por ejemplo TeX Live 2025), que incluya los paquetes `physics`, `pgfornament`, `cjhebrew` y el tema `metropolis`.

```bash
cd tesis && latexmk -pdf main.tex
cd ../presentacion && latexmk -pdf main.tex
```

## Publicaciones

* Huertas-Archila, C. A., Aros-González, J. A. y Espitia-Rico, M. J. (2026). *Stability of Gallium Selenide (GaSe) Monolayer: A First-Principles Study*. European Journal of Applied Physics, 8(6), 20-25. https://doi.org/10.24018/ejphysics.2026.8.6.70817
* Aros-González, J. A., Huertas-Archila, C. A. y Espitia-Rico, M. J. (2026). *Structural and Electronic Properties of Bulk β(2H)-GaSe from First-Principles DFT Calculations with van der Waals Corrections*. Preprint, arXiv. https://doi.org/10.48550/arXiv.2609.10301

## Eventos

* XXX Congreso Nacional de Física, Manizales, Colombia, 2025.
* Compound Semiconductor Week 2026 (CSW2026), Kumamoto, Japón, 2026.
* X Encuentro Regional de Física e I Congreso Internacional de Ciencias Físicas, Universidad de Córdoba, Montería, Colombia, 2026.
