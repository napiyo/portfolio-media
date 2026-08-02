# portfolio-media

Large media for [portfolio-os](https://github.com/napiyo/portfolio-os), served
over GitHub Pages so it stays out of the site's build artifact.

Pages is used rather than a release asset because releases are served as
`application/octet-stream`, which Safari and iOS refuse to play in a `<video>`.
Pages serves `.mp4` as `video/mp4`.

| File | Used by |
| --- | --- |
| `affiliate-rec.mp4` | Raika Photography Affiliate — project demo |
