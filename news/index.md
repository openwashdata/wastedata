# Changelog

## wastedata 1.0.1

- Latitude and longitude are rounded to two decimal places (about one
  kilometre) for all sites. Most sites are household rubbish pits, and
  the earlier precision located single homes. The raw file in
  `data-raw/` holds the rounded coordinates too.
- Title and description state the period the data cover: records were
  submitted between June 2018 and February 2021 (earlier text said 2017
  to 2018).
- No rows or columns were added or removed. Several sites now share the
  same rounded coordinates, so coordinates no longer tell sites apart;
  the README example counts rows instead of distinct coordinates.

## wastedata 1.0.0

- First release.
