# Observatory data, kaimakamis.com

Open data files behind the observatories on [kaimakamis.com](https://kaimakamis.com/): milk, dairy products, meat, trade, feed markets, the Feta Barometer and sheep and goat pox.

The files in `data/` are refreshed automatically every week and the observatory pages read them directly. They are built from public sources, among them ELGO-DIMITRA open data on data.gov.gr, Eurostat, WOAH-WAHIS and USDA.

`data/meat.json` holds the slaughterhouse register of ELGO-DIMITRA and, under the key `eu`, the monthly slaughter statistics of Eurostat for Greece (`apro_mt_pheadm`, carcass weight in thousand tonnes). The two sources do not agree and are not mixed.

`data/milkfc_log.json` is the record of the six-month milk forecast: the first forecast published after each new month of data, never changed afterwards, and the deliveries that came in.

Author: Ioannis Kaimakamis.
