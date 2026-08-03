# World War II bombs beneath Cologne

This is a scrollytelling story about the unexploded World War II bombs still being found in Cologne, Germany, 80 years after the war. It was created as a submission for the Lede Program in Data Journalism at Columbia University.

**Live site:** https://gustavosqueiroz.github.io/bombs-cologne2/

## About

Cologne was one of the most heavily bombed cities in World War II. Between 1940 and 1945, Allied forces carried out 262 air raids and dropped nearly 35,000 tons of bombs on the city. Historians estimate that 10% to 20% never exploded.

This project maps 192 bomb finds from 2014–2019 and 2025–2026, looking at where they cluster and what that means for people living in the city today.

The idea came from the fact that I live here and regularly hear stories about bomb-related evacuations. Hospitals, schools and entire neighborhoods still have to be cleared several times a year. I wanted to understand which parts of the city are most affected and what the chances are of being evacuated depending on where someone lives. It is a simple project, but also a personal one.

## Key findings

- 192 bombs were mapped across 63 of Cologne's 86 districts
- 130 finds (about two-thirds) were high-explosive bombs, the type most likely to trigger evacuations
- In the last three years, the city found 102 bombs, almost three a month. In 2025 alone, nearly 70,000 people were evacuated
- Eight bombs were discovered within 250 meters of a hospital. Five were high-explosive bombs. One was found just 176 meters from Cologne University Hospital, forcing the evacuation of intensive-care patients
- The June 2025 discovery at Deutzer Werft, involving three American bombs, led to the city's largest evacuation since World War II, affecting more than 20,000 people
- Six bombs contained Langzeitzünder (long-delay fuzes), designed to explode hours or even days after impact. Some had to be destroyed in controlled explosions
- Deutz recorded the highest number of high-explosive bomb finds (13), followed by Lindenthal (9) and Zollstock (9)

## Data sources

- **Finds 2014–2019:** address-level records from [Cologne's open data portal](https://www.offenedaten-koeln.de/datasets?k=Kampfmittelfunde+K%C3%B6ln)
- **Finds 2025–2026:** scraped from the city's [official press releases](https://www.stadt-koeln.de/basisdienste/suche/?keywords=Bombenfund), currently the only public source that includes addresses. Data for 2020–2024 is not publicly available. A freedom-of-information request has been filed
- **Hospitals:** [Cologne open data geoportal](https://www.offenedaten-koeln.de/distribution/26f90551f98897123d7cc921f0160901)
- **Annual evacuation totals:** the city's yearly "Bomben-Bilanz" reports

## Methodology

The full workflow is documented in the Jupyter notebook.

The process included reading annual CSV files, scraping press releases, extracting bomb types and weights from German-language descriptions, geocoding addresses with Nominatim/OpenStreetMap, assigning finds to districts and measuring distances between bombs and hospitals using the Haversine formula.

Records involving multiple bombs were split into individual entries. Finds outside Cologne or without a reliable location were excluded from the map.

The notebook reflects the actual reporting process, including dead ends, mistakes and fixes, such as Excel corrupting dates, coordinates and bomb weights.

## Repository contents

- `index.html` — the website
- `bombas.json` and `hospitais.json` — mapped locations
- CSV files — raw data and Datawrapper exports
- `*.ipynb` — the full data workflow and analysis

## New skills & what could have been different

The main goal of this project was to learn data analysis.

I made plenty of mistakes along the way, but I chose this topic because it was both personal and a good excuse to learn new tools. It definitely helped me get better at Python, especially pandas, requests and geopy.

For example, I scraped the city's press releases using BeautifulSoup. It was a small and undocumented source, but it was a good way to learn the process.

I also enjoyed working with Scrollama through Jonathan Soma's template.

At first, I built the maps in Datawrapper and learned a lot from the process. Later, I decided to polish the final presentation and moved the maps to Leaflet. I did use AI to help polish some of the JavaScript and HTML. Even so, it was a great learning process, because it pushed me to go back through the code and understand it better.

With more time, I would have waited for the freedom-of-information request to come back so I could fill in the missing years. I would also have mapped school locations, since several evacuations have affected them, and gone further into the social impact of the problem.

People who are ill, have limited mobility or depend on being at home or out working to earn a living can be hit harder by sudden evacuations. That is a part of the story I would like to explore further.

Site based on the scrollytelling template by [Jonathan Soma](https://github.com/jsoma/page-templates/).
