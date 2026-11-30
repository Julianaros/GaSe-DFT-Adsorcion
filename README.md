# DFT Study of the Adsorption of Cr, Mn, Co and Ni Atoms on the GaSe Monolayer

Undergraduate research thesis for the degree of Physicist, Physics Program, Faculty of Mathematical and Natural Sciences, Universidad Distrital Francisco José de Caldas (Bogotá, Colombia, 2026). Original title: *Evaluación Mediante DFT de la Adsorción de los Átomos de Cromo, Manganeso, Cobalto y Níquel Sobre la Monocapa GaSe*.

**Authors:** Camilo Andrés Huertas Archila and Julián Armando Aros González
**Advisor:** Miguel Espitia Rico, Ph.D.

Developed in the research seedbed *Simulation of Physical Systems Using Multiscale Methods*, part of the research group GEFEM (Grupo de Estudio de Temas de la Física, la Estadística y la Matemática).

Both documents are written in Spanish; the thesis includes an English abstract.

| Document | PDF | Source |
|---|---|---|
| Thesis | [tesis/main.pdf](tesis/main.pdf) | [tesis/](tesis/) |
| Defense presentation | [presentacion/main.pdf](presentacion/main.pdf) | [presentacion/](presentacion/) |

## Summary

This work studies the structural, electronic and magnetic properties of the gallium selenide (GaSe) monolayer and how they change upon adsorption of the transition metals Cr, Mn, Co and Ni. The calculations are first-principles Density Functional Theory (DFT) with the GGA-PBE functional and Van der Waals dispersion corrections (DFT-D2), performed with Quantum ESPRESSO 7.4.

* The pristine monolayer is energetically stable, an indirect-bandgap semiconductor (1.96 eV) and non-magnetic.
* For all four metals the most stable adsorption site is top-selenium (T<sub>Se</sub>). The adsorption energy becomes more negative along the 3*d* series: from -1.160 eV (Cr) to -2.685 eV (Ni).
* Adsorption induces a net magnetization in every case. Cr, Mn and Co drive the monolayer into a half-metallic regime; Ni turns it into a conventional magnetic metal.

## Repository structure

* `tesis/`: thesis source (`main.tex`), one file per chapter and appendix, bibliography (`referencias.bib`) and figures by chapter.
* `presentacion/`: Beamer slides (`main.tex`, metropolis theme) and their images.

## Building

Requires a full LaTeX distribution (for example TeX Live 2025) including the `physics`, `pgfornament` and `cjhebrew` packages and the `metropolis` theme.

```bash
cd tesis && latexmk -pdf main.tex
cd ../presentacion && latexmk -pdf main.tex
```

## Publications

* Huertas-Archila, C. A., Aros-González, J. A., and Espitia-Rico, M. J. (2026). *Stability of Gallium Selenide (GaSe) Monolayer: A First-Principles Study*. European Journal of Applied Physics, 8(6), 20-25. https://doi.org/10.24018/ejphysics.2026.8.6.70817
* Aros-González, J. A., Huertas-Archila, C. A., and Espitia-Rico, M. J. (2026). *Structural and Electronic Properties of Bulk β(2H)-GaSe from First-Principles DFT Calculations with van der Waals Corrections*. Preprint, arXiv. https://doi.org/10.48550/arXiv.2609.10301

## Conference presentations

* XXX Congreso Nacional de Física, Manizales, Colombia, 2025.
* Compound Semiconductor Week 2026 (CSW2026), Kumamoto, Japan, 2026.
* X Encuentro Regional de Física and I Congreso Internacional de Ciencias Físicas, Universidad de Córdoba, Montería, Colombia, 2026.
