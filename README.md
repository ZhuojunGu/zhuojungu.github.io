# Zhuojun Gu — Academic website

Personal academic site built with [al-folio](https://github.com/alshedivat/al-folio).

## Website

https://moomoofarm1.github.io/zhuojungu.github.io/

The repository is a project site, not a user/organization root site. Its Jekyll hostname is configured as `https://moomoofarm1.github.io` and its base URL as `/zhuojungu.github.io`.

## Edit the site

- `_pages/about.md`: biography
- `_pages/research.md`: research directions
- `_bibliography/papers.bib`: publications
- `_pages/projects.md`: software and resources
- `_pages/cv.md`: academic CV
- `_data/socials.yml`: contact and profile links
- `_config.yml`: site-wide settings

Publication data was compiled from Lund University, the Harmony Research Group, and publisher records. The supplied Scholar identifier is linked but not independently verified. Confirm it before enabling citation statistics. LinkedIn links to the owner's previously supplied profile, not to the design reference. No photo or CV PDF is included pending an approved version.

## Deploy

The existing al-folio Deploy site workflow builds Jekyll on pushes to main and publishes the built site to `gh-pages`. In GitHub Settings → Pages, select Deploy from a branch → gh-pages → /(root) after the first successful build. If the branch is not available, enable Actions and run the Deploy site workflow.

See [installation and deployment instructions](docs/INSTALL.md).
