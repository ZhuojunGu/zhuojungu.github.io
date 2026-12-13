# Zhuojun Gu — Academic website

Personal academic site built with [al-folio](https://github.com/alshedivat/al-folio).

## Website

https://moomoofarm1.github.io/zhuojungu.github.io/

The repository is a project site, not a user/organization root site. Its Jekyll hostname is configured as `https://moomoofarm1.github.io` and its base URL as `/zhuojungu.github.io`. To use `https://zhuojungu.github.io/` in the future, the repository must be owned by a user or organization named `zhuojungu`; change both settings after a transfer.

## Deploy

This site uses a custom GitHub Actions workflow, not GitHub's built-in Jekyll builder. Open **Settings → Pages → Build and deployment → Source → GitHub Actions**. The workflow [Deploy site](.github/workflows/deploy.yml) builds and uploads the complete site and deploys it to the github-pages environment on pushes to main. It can also be started manually from the Actions tab. The build uses Ubuntu 24.04 and a supported Ruby 3.3 patch release.

## Edit the site

- `_pages/about.md`: biography
- `_pages/research.md`: research directions
- `_bibliography/papers.bib`: publications
- `_pages/projects.md`: software and resources
- `_pages/cv.md`: selected academic CV (HTML)
- `_data/socials.yml`: contact and profile links
- `_config.yml`: site-wide settings

## Sources and scope

Publications were verified using Lund University, the Harmony Research Group, publisher records, and PubMed; the final journal issue is used where available. Academic appointments are supported by the ITU institutional profile, the VIRTU research group profile, and Christian Hardmeier's public supervision record. The original LinkedIn and Google Scholar pages were not fully accessible; links supplied by the site owner are retained, but citation counts and unverified employment and education details are not included. No third-party portrait or downloadable CV PDF is published.

This is a selected academic record, not a complete export of Google Scholar or LinkedIn.
