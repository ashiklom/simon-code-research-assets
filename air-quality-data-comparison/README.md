# air-quality-data-comparison site data

Per-site Parquet and metrics JSON for the
[air-quality-data-comparison](https://github.com/ashiklom/simon-code-research/tree/main/air-quality-data-comparison)
website (https://ashiklom.github.io/simon-code-research/air-quality-data-comparison/).

- Produced by `mise run sitedata` in that experiment (`site/public/data`), copied here by
  `scripts/publish_site_data.sh`.
- Read by the browser (`site/src/main.js`) from `raw.githubusercontent.com` at the commit pinned in
  the experiment's `site/.env.production` (`VITE_DATA_BASE`).
- Layout: `data/{sites,products,summary,scales}.json`; `data/site/<id>/{daily,monthly}.parquet`,
  `hourly/2023.parquet`, `metrics.json`.

## Superseded (2026-11)

The site no longer reads these files. Since 2026-11 its data lives in the public S3 bucket
`ycgs-use1-public` under `simon-code-research/air-quality-data-comparison/site-data/<version>/`,
served through CloudFront, with the version pinned in the experiment's `site/.env.production`
(see "Publishing the site data" in the experiment's README). The files here are kept unchanged,
at commit `d9d0f12`, as the record of the earlier site.
