---
license: cc-by-4.0
pretty_name: Deal Tech Stack
language:
- en
tags:
- M&A
- deal software
- virtual data room
- pricing
- financing
- vendor landscape
configs:
- config_name: vendors
  data_files: data/vendors.csv
- config_name: price-tiers
  data_files: data/price-tiers.csv
- config_name: needs
  data_files: data/needs.csv
- config_name: category-needs
  data_files: data/category-needs.csv
- config_name: situations
  data_files: data/situations.csv
---

# Deal Tech Stack dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25145239.svg)](https://doi.org/10.5281/zenodo.25145239)

Archived on Zenodo: https://doi.org/10.5281/zenodo.25145239 (all versions: https://doi.org/10.5281/zenodo.25145238).

Software and services used to run an M&A deal or a financing round, from deal CRM to post merger integration, with what each vendor publishes about pricing, sign up, security certifications and buyer needs, quoted from the vendor's own pages.

Source site: https://dealtechstack.com/ (the method, the reading rules and the update log are published there). Version 2026-12-08.

## Files

- `data/vendors.csv`: One row per vendor: category, owner, website, pricing state, lowest listed price, free plan or trial, sign up route and security claims. 133 rows. Columns: category, vendor, owner, website, pricing_state, lowest_listed_price, lowest_listed_currency, lowest_listed_unit, lowest_listed_billing, free_plan, free_trial, free_option_label, signup, security_claims, pricing_url, checked.
- `data/price-tiers.csv`: One row per published price tier: plan, price, currency, unit, billing and limits. 349 rows. Columns: category, vendor, plan, price, currency, unit, billing, limits, pricing_url, checked.
- `data/needs.csv`: Data rooms only: one row per vendor and buyer need, with the level its pages state, the quote, the URL and the check date. 1,587 rows. Columns: vendor, need, level, families_named, quote, url, checked, archived, note.
- `data/category-needs.csv`: Every category: one row per vendor and buyer need, with the level its pages state, the quote, the URL and the check date. 406 rows. Columns: category, vendor, need, level, quote, url, checked, note.
- `data/situations.csv`: Data rooms only: one row per buying situation, condition and vendor, with whether the vendor's pages meet it and the quote URL. 2,143 rows. Columns: situation, situation_heading, condition_need, allowed_levels, vendor, level, meets_condition, in_result, quote_url, checked.
- `data/vendors.json`: vendors.csv as JSON, row for row.
- `data/price-tiers.json`: price-tiers.csv as JSON, row for row.
- `data/needs.json`: needs.csv as JSON, row for row.
- `data/category-needs.json`: category-needs.csv as JSON.
- `data/situations.json`: situations.csv as JSON.

## How it was collected

Every vendor statement is a verbatim quote from a page the vendor published, stored with the address and the date it was read, and checked against the saved page text by a script before release. A blank or "not stated" entry means the pages read did not say it; it is not a finding that the product lacks it. Vendors are in alphabetical order. Nothing in the data is a score, a ranking or a recommendation.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). Please credit Deal Tech Stack and link to https://dealtechstack.com/.

## Citation

Deal Tech Stack (2026). Deal Tech Stack dataset, version 2026-12-08. https://dealtechstack.com/
