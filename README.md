# Attraction ticket prices across booking sites (December 2026)

The same ticket for a famous attraction can cost very different amounts depending on where you book it. This dataset records the price of **the same ticket** for **70 major attractions in 10 cities**, collected on **6 December 2026** from three booking sites: **Headout, Tiqets and Viator**.

- Full study, charts and city-by-city breakdown: https://www.justcityguide.com/research/ticket-prices/
- Free calculator (pick a city and your attractions, see how much you could save): https://www.justcityguide.com/tools/ticket-gap-checker/

## Key findings

| Finding | Value |
|---|---|
| Largest gap | Casa Batlló, Barcelona: €25.00 vs €45.00 (+80%) |
| Largest gap in euros per person | Eiffel Tower, Paris: €58.89 vs €80.49 (+€21.60) |
| Tickets with a gap above 10% | 29 of 70 |
| Cheapest site every time | none |

Cities: Rome, Paris, London, Barcelona, Amsterdam, New York, Dubai, Istanbul, Prague, Budapest.

## City guides

Practical guides for each city in the dataset, with ticket advice for the attractions above:

| City | Guide | Tickets |
|---|---|---|
| Rome | [JustRoma](https://www.justroma.it/) (Italian) | [Biglietti attrazioni Roma](https://www.justroma.it/biglietti/) |
| Paris | [JustParigi](https://www.justparigi.it/) (Italian) | [Biglietti attrazioni Parigi](https://www.justparigi.it/biglietti/) |
| London | [London city guide](https://www.justcityguide.com/london/) | [London attraction tickets](https://www.justcityguide.com/london/tickets/) |
| Barcelona | [Barcelona city guide](https://www.justcityguide.com/barcelona/) | [Barcelona attraction tickets](https://www.justcityguide.com/barcelona/tickets/) |
| Amsterdam | [Amsterdam city guide](https://www.justcityguide.com/amsterdam/) | [Amsterdam tickets and experiences](https://www.justcityguide.com/amsterdam/amsterdam-tickets-experiences-guide/) |
| New York | [New York city guide](https://www.justcityguide.com/new-york/) | [New York tickets and experiences](https://www.justcityguide.com/new-york/new-york-tickets-experiences-guide/) |
| Dubai | [Dubai city guide](https://www.justcityguide.com/dubai/) | [Dubai attraction tickets](https://www.justcityguide.com/dubai/tickets/) |
| Istanbul | [Istanbul city guide](https://www.justcityguide.com/istanbul/) | |
| Prague | [Prague city guide](https://www.justcityguide.com/prague/) | |
| Budapest | [Budapest city guide](https://www.justcityguide.com/budapest/) | |

## File

`justcityguide-ticket-prices.csv` — one row per offer.

| Column | Description |
|---|---|
| `snapshot_date` | Date the price was collected (YYYY-MM-DD) |
| `city` | City name (English) |
| `city_id` | Internal city identifier |
| `attraction` | Attraction name (English) |
| `search` | Search term used |
| `ticket_compared` | The ticket type compared across sites (e.g. standard entry ticket, entry with audio guide) |
| `platform` | Booking site (headout, tiqets, viator) |
| `price_eur` | Lowest listed price for that ticket on that site, in EUR, per adult |
| `listing_title` | Title of the listing as shown on the booking site |

## Method

For each attraction we picked one ticket type that is sold on at least two of the three sites (for example "standard entry ticket"), and recorded the lowest listed adult price for that ticket on each site on the same day. Guided tours, combos, sunset visits and other different products are excluded, because they are not the same ticket. Prices change daily; this is a snapshot, not a live feed. Official ticket offices are not part of the comparison.

## Licence

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use it freely, including in articles and charts, as long as you credit **JustCityGuide** and link to https://www.justcityguide.com/research/ticket-prices/.

## Contact

Questions or requests for city-level data: open an issue in this repository.
