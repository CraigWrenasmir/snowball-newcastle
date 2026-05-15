# Ralph Snowball — Newcastle Collection Showcase

A browsable, searchable, filterable showcase of every photograph attributed
to Ralph Snowball in the University of Newcastle Library's Special Collections
catalogue — **5,204 records**, including 256 archival masters scanned at
7,000+ pixels wide.

Live: <https://craigwrenasmir.github.io/snowball-newcastle/>

## How it works

- The catalogue records were harvested via the Axiell IMu API at
  `newcastle-collections.ncc.nsw.gov.au` (the highest-resolution media
  file per record was selected automatically).
- Categories, locations and dates are extracted from titles and notes
  with regular-expression rules. The data lives in
  [`manifest.json`](manifest.json).
- The page is a single static HTML file with vanilla JS, no build step.
- Thumbnails (~700 px) are served from this GitHub Pages repo.
  Full-screen "view" JPEGs (1,800 px) and the original archival masters
  live on a Cloudflare R2 bucket.

## Credit

Images created by **Ralph Snowball**, held by the
[University of Newcastle Library's Special Collections](https://newcastle.edu.au/library).
