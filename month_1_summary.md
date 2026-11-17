## School Accessibility Analysis – Kaduna South LGA

### 200-Metre School Buffer Map

![200-metre buffer analysis of schools in Kaduna South LGA](Image/Schools_KD_South_Buffer_200m.png)

*Figure 1: 200-metre buffer coverage of schools in Kaduna South LGA.*

### Research Question

How accessible are schools in Kaduna South Local Government Area, Kaduna State, in terms of proximity, buffer-based coverage and the average distance between schools?

### Analysis Performed

I used the **Buffer tool** on the `school.gpkg` dataset to create a 200-metre buffer around each school. The aim was to examine the coverage of schools and identify areas where their buffer zones overlap.

### Approach and Findings

I initially assumed that a larger buffer would be appropriate because Local Government Areas generally cover large geographical areas. I started with a 5 km buffer, but it covered almost the entire study area. The 500-metre buffer also produced extensive coverage.

To determine a more suitable distance, I used the QGIS measuring tool to measure the width of the LGA at its two widest points. The distance was approximately **6.894 km**. Based on this measurement and the results of the initial tests, I settled on a 200-metre buffer.

### Key Observation

One of the most interesting findings was the considerable overlap between the school buffer zones. Approximately 70% of the buffer coverage overlaps, suggesting that schools are relatively concentrated within parts of the study area.

This observation is particularly interesting given Kaduna State's reputation as the *Centre of Learning*.

### Further Data Requirements

No additional datasets are currently required for this stage of the analysis. However, further work could examine the average distance between schools and provide a better understanding of their spatial distribution across Kaduna South LGA.
