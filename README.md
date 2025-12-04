# About

This is a project where I was using testing cleaning and extracting data using just python.

# Data

Data was sourced from [Ember](https://ember-energy.org) website and corresponds to [Monthly Electricity Data](https://ember-energy.org/data/monthly-electricity-data/) and [Monthly Wind and Solar Capacity Data](https://ember-energy.org/data/monthly-wind-and-solar-capacity-data/) datasets.

# Results

I managed to clean data and plot two graphs that could be extracted from the data:

Electricity Demand    | Capacity of Renewable Energy
:--------------------:|:--------------------:
![Electricity Demand in Europe](./images/demand.png)|![Renewable energy capacity in Europe](./images/renewable_capacity.png)

With following insights:

> Looking at the values and units used in the graph, we can see that renewable energy can supply order of magnitude less power than is required in an hour at any given time.
>That means that it is unlikely that this sort of energy will push out fossil fuels any time soon, making them a sound investment.

# Accessing the Files

Work was saved in jupyter notebook. If you want to access it, you need to have python and pip installed and (preferably working in venv) run the following command:
> pip install -r requirements.txt

After which, the files can be viewed using:
> jupyter notebook