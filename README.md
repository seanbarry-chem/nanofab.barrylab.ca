# CU Nanofab website (repo: nanofab.barrylab.ca)

Source for **https://nanofab.barrylab.ca**, ported from https://carleton.ca/nanofab/ on 2026-12-31. Built with [Quarto](https://quarto.org) and published by GitHub Pages on every push to `main`.

One `.qmd` file per page; tools are in `tools/`. Preview locally with `quarto preview`.

`brand/` holds the shared Barry Lab styles (`barrylab.css`) and the nanofab's own logo and icons, which replace the Barry Lab ones on this site. Keep `barrylab.css` the same as on the other barrylab.ca sites. The header, menu and footer are in `assets/template.html`, and nanofab-only styles are in `assets/site.css`. New pages need a line in the menu there.

## Before launch

- [ ] Settings → Pages: source "GitHub Actions", custom domain `nanofab.barrylab.ca`.
- [ ] Then, at Rebel, add `CNAME` record `nanofab` → `seanbarry-chem.github.io`.
- [ ] Turn on Enforce HTTPS once the certificate is issued.
