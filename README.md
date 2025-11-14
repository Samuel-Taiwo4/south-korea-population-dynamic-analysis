# South Korea Population Dynamics Analysis 📊🇰🇷

## Overview

Welcome to the **South Korea Population Dynamics Analysis** repository! This project analyzes South Korea’s population changes from 2004 to 2023 using the logistic population model. We estimate key parameters like growth rate and carrying capacity to predict the population for 2030, 2040, and 2050.

---

## Key Features

* **Historical Data Analysis 📈**: Examines population trends over the past two decades.
* **Logistic Population Model 🧮**: Applies the logistic growth model to understand population dynamics.
* **Future Predictions 🔮**: Provides population forecasts for 2030, 2040, and 2050.
* **Factors Influencing Population 🌍**: Discusses impacts of birth rates, healthcare, economy, and migration.

---

## Data Sources

Population data were obtained from the **World Bank Open Data**.

---

## Model Used

The logistic population model is defined as:

[
P(t) = \frac{P_0 + (M - P_0)e^{-kt}}{1 + \left(\frac{M}{P_0} - 1\right)e^{-kt}}
]

Where:

* (P(t)) = population at time (t)
* (P_0) = initial population
* (M) = carrying capacity
* (k) = growth rate constant

From the differential equation:
[
\frac{dP}{dt} = kP(M - P)
]

we estimated (k) and (M) to model population growth.

---

## Results

The model predicts South Korea’s population will stabilize near the carrying capacity with minimal fluctuations from 2030 onwards.

---

## Usage

This repository contains scripts for data analysis and modeling along with the data files.

* Explore the **scripts/** folder for implementation details.
* Find population data in the **data/** folder.

---

## Contributions

Contributions to improve analysis or predictions are welcome! Please open an issue or submit a pull request.

---

## Contact

For inquiries, reach out at:
📧 [samueltaiwo856@gmail.com](mailto:samueltaiwo856@gmail.com)

---

## License

This project is licensed under the MIT License. See the LICENSE file for details.
