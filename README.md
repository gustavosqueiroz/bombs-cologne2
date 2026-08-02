# World War II bombs beneath Cologne

This is a scrollytelling data story mapping the unexploded World War II ordnance still being unearthed in Cologne, Germany, eighty years after the war. It was made as a submission for the Lede Program for Data Journalism at Columbia.

**Live site:** https://gustavosqueiroz.github.io/bombs-cologne2/

## About

Cologne was among the most heavily bombed cities of WWII: 262 air raids dropped nearly 35,000 tons of bombs. Historians estimate 10–20% never detonated. This project maps 192 ordnance finds (2014–2019 and 2025–2026) and analyzes where they cluster.

The idea came because I live here and have heard many stories about how common evacuations are and how they still disrupt residents' lives. There are several cases per month in which hospitals and schools have to be evacuated. I wanted to check the chances of someone being evacuated based on where they live in the city. It is a simple, personal project. 

## Key findings

- 192 bombs were mapped across 63 of Cologne's 86 districts
- 130 finds (two thirds) are high-explosive bombs, type that mainly forces evacuations
- In the last three years the city found 102 bombs, nearly three a month. In 2025 alone, almost 70,000 people had to leave their homes
- Eight bombs were found within 250 meters of a hospital, five of them high-explosive; one surfaced 176 meters from the university hospital, forcing the evacuation of intensive-care patients
- The June 2025 find at Deutzer Werft (three American bombs) triggered the city's largest evacuation since the war: more than 20,000 people
- Six finds carried Langzeitzünder (long-delay fuzes), designed to detonate hours or days after impact; some had to be detonated in controlled explosions
- Deutz is the most-hit district (13 high-explosive finds), followed by Lindenthal (9) and Zollstock (9)

## Data sources

- **Finds 2014–2019:** address-level records from Cologne's open data portal (https://www.offenedaten-koeln.de/datasets?k=Kampfmittelfunde+K%C3%B6ln)
- **Finds 2025–2026:** scraped from the city's official press releases — the only public traces with addresses (https://www.stadt-koeln.de/basisdienste/suche/?keywords=Bombenfund). 2020–2024 are sadly missing entirely. A freedom-of-information request for those years has been filed
- **Hospitals:** Cologne open data geoportal (https://www.offenedaten-koeln.de/distribution/26f90551f98897123d7cc921f0160901)
- **Annual evacuation totals:** the city's official year-end summaries ("Bomben-Bilanz")

## Methodology

The full pipeline is documented in the Jupyter notebook: reading the yearly CSVs, scraping press releases, extracting bomb weight and type from free-text German descriptions, geocoding addresses with Nominatim/OpenStreetMap, reverse-geocoding districts, and cross-referencing finds with hospital locations (Haversine distance). Multi-bomb records were split into individual rows. Finds outside Cologne or without a resolvable location were left off the map.

The notebook records the real process, including dead ends, bugs found and fixed (Excel corrupting weights, dates and coordinates), and manual steps.

## Repository contents

- `index.html` — the website
- `bombas.json` and `hospitais.json` — the mapped points
- CSVs — raw inputs and the Datawrapper export
- `*.ipynb` — the full data pipeline and analysis

## New skills & what could have been different

Learning data analysis was my main goal. I committed a lot of mistakes while making this project, but I chose it because it was both personal and something that would push me to use different tools. It definitely helped me get better at Python (pandas, requests, geopy). The press releases, for example, were scraped using BeautifulSoup. It was an undocumented API with only a handful of entries, but I decided to scrape it anyway to learn the process. I also enjoyed digging into Scrollama, using Soma's template.

Regarding the maps, I first produced them on Datawrapper and got better at it, but then decided to polish things for the final presentation. That's why I applied Leaflet, though in this case I did use AI assistance to polish both the JavaScript and the HTML. Even so, it was a great process, as I am now working my way backwards through the code and getting a better understanding of it.

With more time, I would have waited for the freedom-of-information request to fill in the missing years. I would also have cross-referenced the bombs with school locations, which have caused several evacuations, and pushed the analysis into the social layers of the problem — among those affected are people who face greater difficulties due to illness, for example, or who depend on being at home (or out on the street) to earn a living.

Site based on the scrollytelling template by [Jonathan Soma](https://github.com/jsoma/page-templates/).
