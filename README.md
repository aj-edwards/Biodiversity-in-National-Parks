# Biodiversity in National Parks

Conservation status patterns and wildlife sightings across four U.S. national parks using National Parks Service data (`species_info.csv` and `observations.csv`)[cite: 11].

## Key Findings
* **Protection Rates vs. Raw Counts:** **Mammals** (**17.05%**) and **Birds** (**15.37%**) show the highest proportions of species with a conservation status, while **Vascular Plants** have 46 protected species but only a **1.08%** protection rate due to their large total species count[cite: 8].
* **Statistical Significance:** Chi-square tests ($\alpha = 0.05$) indicate statistically significant differences in protection rates for **Mammals vs. Reptiles** ($p = 0.0384$) and **Mammals vs. Vascular Plants** ($p < 0.0001$), whereas **Mammals vs. Birds** ($p = 0.6876$) is not statistically significant[cite: 9].
* **Sightings Across Parks (7-Day Window):** **Yellowstone National Park** recorded the highest total observations (**1,443,562**), followed by **Yosemite** (**863,332**), **Bryce** (**576,025**), and **Great Smoky Mountains** (**431,820**)[cite: 10].

## Deliverables
* **Presentation Deck (PDF):** [Biodiversity in National Parks Slides](biodiversity_national_parks.pdf)
* **Jupyter Notebook:** [Biodiversity Analysis Notebook](biodiversity_in_national_parks.ipynb)

## Tools & Libraries
Python, pandas, NumPy, seaborn, Matplotlib, SciPy
