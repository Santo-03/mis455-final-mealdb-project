# World Explorer – Country & Weather Finder

A single-page MIS455 course project by Shahrin Razzak Santo (Student ID 2210103). Search for countries by name, browse their profiles, and open a card to see current weather in its capital city.

## Assignment requirements and features

1. Fetch country data from a real API.
2. Search by name using the Search button, Enter, or a suggested country.
3. Render matching country profiles dynamically with flags, common and official names, capitals, population, region, subregion, continent, area, currencies, languages, ISO codes, and time zones.
4. Arrange the cards with a responsive CSS Grid.
5. Provide a **More Details** button on each card.
6. Fetch current capital-city weather with that card's coordinates and display temperature, feels-like temperature, humidity, wind speed, surface pressure, condition, and local update time. Use **Close Details** to collapse the panel.
7. Provide single-page navigation, a course footer, and API attribution.
8. Adapt the layout for desktop, tablet, and mobile screens.
9. Keep all assets at the project root for static GitHub and Netlify hosting.

Search and weather requests report progress, network failures, and slow requests. Missing individual values display **Not Available**. A country without capital coordinates shows a message in its weather panel.

## Technologies and APIs

The site uses HTML, CSS, and vanilla JavaScript. There are no dependencies to install, build commands to run, or API keys to configure.

- [REST Countries community-hosted v3.1 instance](https://restcountries.conventus.de/) supplies country data through `GET /v3.1/name/{country}`. Its response is an array of country records, with capital coordinates in `capitalInfo.latlng`. This instance supports browser CORS and uses a snapshot of REST Countries data, so population figures can differ from newer estimates.
- [Official REST Countries documentation](https://restcountries.com/docs/countries) describes the current hosted v5 API. The [legacy endpoint has been retired](https://restcountries.com/docs/countries/legacy-api-deprecation), and v5 requires an API key and an allowed browser origin. The community instance keeps the assignment's original response format and allows a static frontend without exposing credentials.
- [Open-Meteo Forecast API](https://open-meteo.com/en/docs) supplies the current weather through `GET /v1/forecast`. The project reads the `current` fields and uses the local timezone at the selected capital. Weather data by [Open-Meteo](https://open-meteo.com/).

## Run locally

Open the folder in VS Code and serve it with Live Server, or run the following command in the folder and open [localhost:8000](http://localhost:8000/).

```sh
python3 -m http.server 8000
```

Use a current browser and an internet connection for the country, flag, and weather requests.

## Upload to GitHub

1. Create an empty GitHub repository named `country-weather-explorer`.
2. Open a terminal in the supplied `country-weather-explorer` folder. Keep the website files at the repository root.
3. If you are starting from an untracked copy, run the following commands to create the local repository and commit.

```sh
git init -b main
git add index.html style.css script.js README.md
git commit -m "Completed MIS455 Country and Weather API Assignment"
```

4. Replace `YOUR-USERNAME` with your GitHub username, then connect the repository and push.

```sh
git remote add origin https://github.com/YOUR-USERNAME/country-weather-explorer.git
git push -u origin main
```

## Deploy to Netlify

1. In Netlify, choose **Add new project → Import a Git repository**, then select GitHub and the project repository.
2. Use the settings below and deploy. The suggested project name is `mis455-country-weather-explorer`.
3. Open the published URL, search for a country, and expand its weather panel to confirm the deployed origin can use both APIs.

| Setting | Value |
| --- | --- |
| Branch | `main` |
| Base directory | Leave empty |
| Build command | Leave empty |
| Publish directory | `.` |

See [Netlify's repository deployment guide](https://docs.netlify.com/start/quickstarts/deploy-from-repository/) for screenshots and account setup.
# mis455-final-mealdb-project
# mis455-final-mealdb-project
