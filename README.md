# Modeling the discharge of the Fontaine de Vaucluse karst spring

The Fontaine de Vaucluse is a large karst spring in the south of France. In this project I simulate its daily discharge from rainfall and evapotranspiration with a simple reservoir model written in Python. Coupled with weather forecasts, this kind of model can help water managers to estimate the discharge a few weeks in advance.

This is a course project from my Bachelor in Data Science, for a class on modeling environmental systems. The lab is based on the article by [Fleury et al. (2007)](https://doi.org/10.1016/j.jhydrol.2007.07.014). The data, the area of the catchment, the structure and equations of the model, a first set of parameters, a date conversion function and the main lines of the calibration method were given in the course. I wrote the rest of the code, the figures and the analysis.

## Data

The data cover the period from 1 September 1994 to 31 August 2000. The files have French names and headers:

- `data/FontaineVauclusePluieDebit.txt`: day number, date, rainfall (mm/day) and discharge at the spring (m³/s)
- `data/FontaineDeVaucluseEtp.txt`: day number, date and potential evapotranspiration (mm/day), with about one value per month

## Method

The model has three reservoirs. The soil stores the rain and loses water by evapotranspiration. When it is full, the excess water infiltrates into the karst. This water is shared between a slow and a fast reservoir, and the sum of their outflows gives the discharge at the spring.

I first run the model with the parameters given in the course and check the water balance. Then I test 8192 other parameter sets, sampled with a Sobol sequence. I use one year of warm-up, three years of calibration and two years of validation. The scores are the Nash-Sutcliffe efficiency (NSE) and the Kling-Gupta efficiency (KGE), where 1 is a perfect model. For each criterion, I keep the sets with a calibration score above 0.92 and compute a performance-weighted mean of their simulations.

## Results

With the course parameters, the model has an NSE of 0.91 and a KGE of 0.89 over the full period, warm-up year included. The total infiltration in the model is only 1.43% higher than the volume measured at the spring.

![Observed and modeled discharge with the course parameters](images/observed_vs_modeled.png)

For the calibration, 14 sets pass the threshold for the NSE and 93 for the KGE. The weighted means are better than the course parameters on the calibration period, but not on the validation period:

| Simulation | Criterion | Calibration | Validation |
|---|---|---|---|
| Weighted mean (NSE sets) | NSE | 0.9321 | 0.7395 |
| Course parameters | NSE | 0.9296 | 0.7668 |
| Weighted mean (KGE sets) | KGE | 0.9581 | 0.7812 |
| Course parameters | KGE | 0.8849 | 0.8474 |

This suggests that my calibrated parameters are a bit overfitted to the calibration period.

![Retained simulations and performance-weighted mean for each criterion](images/retained_simulations.png)

## Limits

- The model is very simple and uses the average rain over the catchment. It has difficulties with the peaks and tends to underestimate discharges above about 40 m³/s.
- The reservoirs are empty at the start, so the first weeks of the simulation are not realistic.
- The validation period is drier than the calibration period, and the performance is lower there.
- The observed discharge often leaves the 95% range of the retained simulations during the peaks.

## How to run

You need Python 3 and Jupyter.

```
pip install -r requirements.txt
jupyter notebook fontaine_de_vaucluse_model.ipynb
```

Then run all the cells from the folder of the project. It takes about one minute, mostly for the 8192 simulations.

## Reference

Fleury, P., Plagnes, V., Bakalowicz, M. (2007). Modelling of the functioning of karst aquifers with a reservoir model: Application to Fontaine de Vaucluse (South of France). *Journal of Hydrology*, 345(1-2), 38-49. https://doi.org/10.1016/j.jhydrol.2007.07.014
