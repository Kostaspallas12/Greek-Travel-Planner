# Greek Travel Planner

**Road trip planner for Greece**: enter where you start and where you're going, and get the route, fuel and toll costs, ferries to the islands, the weather on the way and things to do when you arrive. In Greek and English.

**Live:** [greek-travel-planner.netlify.app](https://greek-travel-planner.netlify.app/)

![Greek Travel Planner home page](docs/screenshot.png)

---

## What it does

- **Route with stops**: distance and driving time for the whole trip, with stops along the way.
- **Fuel cost** from your car's consumption and the fuel price.
- **Tolls**: pick the motorways you'll use and the toll cost is added to the total.
- **Ferries to the islands**: when the destination is an island, the app finds the ferry lines and compares the ways to get there, including the road leg and an optional vehicle ticket.
- **Weather on the way**: the forecast for each stop on the day you travel.
- **Sights and a day-by-day plan** for the destination, based on your interests and the number of days.
- **Save as PDF**: the whole plan with every cost, ready to print or share.

## Tech

- Plain **HTML, CSS and JavaScript**, no framework and no build step
- **Geoapify** for geocoding, routing and places
- **Open-Meteo** for weather forecasts
- **Netlify** hosting and a **Netlify Function**

## Keeping the API key safe

The Geoapify key never reaches the browser. The app calls a small serverless function ([`netlify/functions/geoapify.mjs`](netlify/functions/geoapify.mjs)) that adds the key on the server. The function only forwards the four request types the app uses and the parameters each one needs, and it limits their length, so nobody can use the key for other requests.

## Ferry data

There is no free API for Greek ferry schedules, so the lines, typical times and prices are kept by hand in [`ferries.js`](ferries.js). The app shows them as estimates and links to the operators for exact schedules.

## Structure

```
index.html                  page layout and sections
app.js                      trip planning, costs, weather, sights, PDF, Greek/English text
ferries.js                  islands and ferry lines
icons.js                    line icons
netlify/functions/          serverless proxy that keeps the API key on the server
```

## Run locally

```bash
npm install -g netlify-cli
netlify dev
```

Set `GEOAPIFY_KEY` in your Netlify environment variables (or a local `.env` file) so the function can reach Geoapify.
