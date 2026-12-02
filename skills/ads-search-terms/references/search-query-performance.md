# Search Query Performance beside the search term report

- cx reads Search Query Performance through cx-amazon-sp-api, for a seller whose brand is in Amazon Brand Registry and whose application has the Brand Analytics role; without either, cx has the search term report only. (S28)
- the amazon-sp-api skill's references/door.md: the report's fields, periods, options and who can get it.

## What it shows that the search term report cannot

- For each of an ASIN's top queries, how often shoppers searched it and the query's impressions, clicks, cart adds and purchases across every product on the search results page. (S25)
- The ASIN's share of each, organic and Sponsored Products results together. (S25)
- Its queries come from search results, organic ones included, while the search term report holds only terms with an ad click. (S25, S1)

## What it cannot show

- Which part of the ASIN's counts came from its ads: no field separates paid from organic. (S26)
- Cost, spend or ad sales. (S26)
- Queries beyond the top ones; the dashboard's Brand view holds at most 1,000. (S26)
- A day: its periods are Sunday–Saturday weeks, months and quarters, generally available within 72 hours of a period's close. (S26)
- A brand row or another brand's product: the API report has the seller's ASIN rows only. (S26)
- Whether Sponsored Brands or Sponsored Display results are counted: no Amazon page says. (S26)

## Reading the two together

- Amazon does not recommend comparing metric names across dashboards, advertising dashboards among them. (S27)
- A Search Query Performance impression is the ASIN shown on the search results page, organic or sponsored; a search term report impression is the ad's own. (S27, S1)
- The console's Sponsored Products search term impression share is a share of ad impressions only, and is not in the API; the ASIN's Search Query Performance share is of all search-results impressions. (S27, R16)
- No Amazon page read says that a search term report term is spelled as the same Search Query Performance query, or that an ad's clicks on a term are counted inside the ASIN's clicks for that query. (S27)
