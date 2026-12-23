# San Diego Crime Rate by Region

An interactive D3.js map of crime rates across San Diego County's police jurisdictions from 2009 to 2021.

**[View the live map](https://vbommisetty.github.io/dsc106-project3-final/)**

![Map of San Diego County with a colored circle for each jurisdiction](preview.png)

- **Circle size** shows the crime rate per 1,000 people.
- **Circle color** shows the share of crime that is violent, from green (0%) to red (35%).
- **The slider** changes the year, and hovering over a circle shows its exact numbers.

Plain HTML, CSS, and D3.js, with data from SANDAG in `SANDAG_Crime_Data_20240512.csv`. To run it locally, start `python -m http.server` in this folder and open http://localhost:8000.

Made by Vai Bommisetty, Liam Manatt, and Ojas Vashishtha for DSC 106 (Data Visualization) at UC San Diego, spring 2024. We worked on every part together.
