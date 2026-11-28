# DMHL Ducks Calendar

Automated DMHL schedule scraper for the **Ducks**.

The GitHub Actions workflow checks the DMHL schedule daily, scrolls the dynamic page, extracts games mentioning the team, and publishes an Apple Calendar file.

After enabling GitHub Pages for this repository, subscribe in Apple Calendar using:

`https://54585.github.io/dmhl-hockey-calendar-Ducks/ducks.ics`

The scraper also saves the raw schedule text and parsed data under `data/` for troubleshooting.
