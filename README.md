# 2DMD at a Glance: An easy access, manipulation, visualization, and analysis of the datasets

This repository is part of publication [Combined DFT/GNN analysis of compositional disorder and defects in MeX₂ (Me = Mo, W; X = S, Se) monolayers](https://doi.org/10.1088/2053-1583/aeb142).

## Introduction
The rational design of new materials, as well as materials with desired and remarkable properties, is one of the central problems in modern computational chemistry and theoretical materials science. 
In turn, two-dimensional (2D) materials represent an important subset of the whole library of all possible materials.
The 2D Material Defect (2DMD) [datasets](https://constructor.app/platform/open/2d-materials-point-defects/) was created using density functional theory (DFT) calculations to facilitate the application of machine learning methods and the development of new efficient data-driven approaches in the study and design of new 2D materials.
For more detailed information, the users are referred to the original [paper](https://www.nature.com/articles/s41699-023-00369-1).
The datasets contain the thermodynamic and electronic properties of point defects in monolayers (bases) of MoS<sub>2</sub>, WSe<sub>2</sub>, hBN, GaSe, InSe, and black phosphorus.
For the broad scientific community and non-specialists/newcomers in the field of machine learning, we present ready-made solutions for accessing DFT-derived data, visual and numerical analysis, and data manipulation tools.

## How to use
The '2DMD at a Glance' Jupyter Notebook is designed according to the functional programming paradigm to make it easier for non-programmers to interact with this piece of code.
1) The zipped version of the 2DMD datasets (5.4 MB, 2d-materials-point-defects-all.zip) will be downloaded automatically and stored in the folder from which the Jupyter Notebook "2DMD at a Glance" was started.
2) Without prior unpacking, the datasets are converted to a Pandas dataframe format , allowing easy access and manipulation of the data, and saved for later use.
3) The code contains ready-made solutions for easy data access, visual and numerical analysis, and data manipulation tools.

![pipeline](figures/pipeline.png)

## Library Requirements
The developed tools do not require any proprietary software. 
In addition to the Python standard library, the [NumPy](https://numpy.org/), [scikit-learn](https://scikit-learn.org), and [Pandas](https://pandas.pydata.org/) libraries are used to process and store data and provide quick and easy access. 
For plotting and statistical data visualization, the [Matplotlib](https://matplotlib.org/) and [Seaborn](https://seaborn.pydata.org/) libraries are required. 
To handle crystal structures, the [Pymatgen](https://pymatgen.org/) open-source Python library for materials analysis is used. 
For parallel running, the [JobLib](https://joblib.readthedocs.io/en/stable/) toolbox for Python is reqired.
To install (if needed), follow the installation tutorials.

## Citation

### Using the 2DMD datasets

If you use the 2DMD datasets, please cite the original dataset publication:

Huang, P., Lukin, R., et al. *Unveiling the complex structure-property correlation of defects in 2D materials based on high throughput datasets*. npj 2D Materials and Applications **7**, 6 (2023). https://doi.org/10.1038/s41699-023-00369-1

### Using this code

If you also use the code in this repository to access, process, visualize, or analyze the datasets, we would appreciate an additional citation to [2DMD_at_a_Glance](https://github.com/AIRI-Institute/2DMD_at_a_Glance) or to our accompanying paper below. This acknowledgment is in addition to the citation of the original dataset publication.

```bibtex
@article{Eremin2026DFTGNN,
  title   = {Combined {DFT/GNN} analysis of compositional disorder and defects in {MeX$_2$} ({Me} = {Mo}, {W}; {X} = {S}, {Se}) monolayers},
  author  = {Eremin, Roman A and Krautsou, Aliaksei V and Humonen, Innokentiy S and Ryabov, Alexander A and Khrabrov, Kuzma A and Dembitskiy, Artem D and Solovykh, Aleksandr A and Antropov, Aleksandr S and Efimov, Albert R and Novoselov, Kostya S and Budennyy, Semen A},
  journal = {2D Materials},
  year    = {2026},
  volume  = {13},
  number  = {4},
  pages   = {045025},
  doi     = {10.1088/2053-1583/aeb142},
  url     = {https://doi.org/10.1088/2053-1583/aeb142}
}
```
