<<<<<<< HEAD
# Synthetic Data Generation & Data Ethics (CRISP-DM)

Demonstrating how a technically legal data monetisation practice 
can be statistically unfounded and ethically harmful, using hotel 
booking data and synthetic data generation.

## Overview

BookItNow, a fictional online travel agency (OTA), collects guest 
booking data to facilitate hotel reservations. It then repurposes 
that data without guest consent to sell nationality-based average 
daily rate (ADR) insights to hotels. Guests consented to their 
data being used for bookings, not to having their nationality 
packaged and sold as a commercial product.

The ethical violation is purpose limitation. The effect is 
discrimination.

Hotels use these insights to deprioritise certain nationalities 
from premium offers. No individual is identified and the OTA sells 
aggregated statistics. Technically legal. Ethically wrong.

**Dataset:** Hotel booking records, 116,931 rows across two 
properties (Antonio et al., 2019)  
**Tools:** Python, pandas, Jupyter, scipy

## Findings

The insight looks credible on the surface. There is a gap of over 
€200 between the highest and lowest ADR nationality segments. But 
the statistical foundation is too thin to support it. 111 of 176 
nationality segments do not clear the OTA's own floor of 30 
bookings. Of the 20 segments the OTA actually sells, 11 still have 
under 100 bookings. The signal is statistical noise amplified by 
small samples, not a meaningful difference between nationalities.

Synthetic data exposed this. We generated synthetic records for 
the 12 most fragile segments using Gaussian sampling with 
regression toward the grand mean of €103. The extreme ADR signals 
weakened significantly. High value segments came down. 
Deprioritised segments came up. The nationality gap was not real.

The more serious problem is what happens when hotels act on it. 
Graph 4 simulates the consequence of hotels repeatedly using this 
flawed insight. Deprioritised guests stop booking through the OTA 
entirely and by round 3 the OTA's own commission drops 33.6%. The 
product that generates revenue ends up destroying it.

## Structure
```
src/
├── data/
│   ├── raw/          # Original hotel datasets (H1, H2)
│   └── clean/        # Merged dataset + synthetic data
├── notebooks/
│   ├── 01_clean.ipynb      # EDA and data cleaning
│   ├── 02_synthetic.ipynb  # Synthetic data generation
│   └── 03_visuals.ipynb    # Visualisations
└── outputs/
    └── figures/      # Generated graphs

poster.pdf            # Ethics advocacy poster
References.txt
```

## References

See References.txt
=======
# ds774-group-assignment
>>>>>>> d27d65105b5a5dc2d6292ea7bac0dc39e2aa7e6b
