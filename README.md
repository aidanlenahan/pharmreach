<p align="center">
  <img src="banner.jpg" alt="PharmReach" width="160">
</p>

# PharmReach
HackRU 2026 at Rutgers University, developed in 24 hours<br>
[pharmreach.tech](https://pharmreach.tech)

## What it does

Search for an over-the-counter medicine and PharmReach shows which nearby pharmacies have it, what it costs, and how
long and how much it takes to get there on foot, by bike, by car or by public transit. Medicine and trip cost are added
up, so you can compare the real total. If you don't know what to search for, the medication helper suggests products
for a symptom.

It covers CVS and Walgreens stores in and around Hoboken, NJ. Prices and stock are dated snapshots, not live data.

| Compare pharmacies | Route and total cost | Mobile |
|---|---|---|
| ![Results table comparing pharmacies by price, stock and travel time](docs/screenshots/results.png) | ![Pharmacy details with travel options and total cost](docs/screenshots/details.png) | ![Results on a phone](docs/screenshots/mobile.png) |

## Inspiration

I, Aidan, moved to Hoboken as a student at Stevens Institute of Technology. Currently, I’m on Accutane, meaning I must pick up a script monthly. As I’m now in an area I’m unfamiliar with, getting a monthly script can be difficult to coordinate, especially since I do not have a car. Accutane causes other side effects too, meaning it wasn’t just Accutane I had to pick up. A fully-implemented website like PharmReach would make my situation extremely easier.

## How we built it

At first, we did research on a term called Pharmacy Deserts, which we learned are areas where there aren’t a lot of pharmacy locations. This makes it difficult for people without cars or those who are low-income to get access to potentially critical medication.

From there, we did market research on where these areas are, and found out that New Jersey hugely qualifies as a Pharmacy Desert in certain places due to the mismatch in human population with pharmacy population.

We then researched and compiled 6 databases of pharmacies, along with specific details about those pharmacies, and searched for the availability of certain medications for each of those pharmacies, then we input that into a map along with transportation data.

### Built with

React, TypeScript and Vite on the front end; a Python standard-library server; Gemini for the medication helper;
OpenStreetMap for maps and OpenTripPlanner for routes. More in [TECHSTACK.md](TECHSTACK.md).

## Run it locally

You need Python 3.9+ and Node.js 22.12+ (with Corepack).

```bash
git clone https://github.com/aidanlenahan/pharmreach.git && cd pharmreach
cd frontend && corepack pnpm install --frozen-lockfile && corepack pnpm build && cd ..
python3 backend/serve.py   # http://127.0.0.1:4173
```

Without OpenTripPlanner running, travel times are estimates. The medication helper needs a `GEMINI_API_KEY` in `.env`
(copy [`.env.example`](.env.example)). [frontend/SETUP.md](frontend/SETUP.md) covers live routing, development mode and
deployment.

Run the backend tests with `python3 -m unittest discover -s backend/tests`.

### Branches

- `main`: the full app, with the Python server, Gemini and OpenTripPlanner.
- `static-site`: the version live at [pharmreach.tech](https://pharmreach.tech). It runs entirely in the browser on
  GitHub Pages, with estimated travel times and a keyword-based helper instead of Gemini.

## Accomplishments

- Open Trip Planner (OTP) capability finds the best route based on transportation needs. It is consistent with Google and Apple Maps.
- Gemini chat integration, which allows users to talk to it about their symptoms, which it will then recommend certain medications and the specific links of that medication on local pharmacy websites.
- Efficient interactive map that shows pharmacy locations.

## Challenges

Getting the data for the stock of medicines/products in each pharmacy. It took a long time to get price data then eventually add it into the website.

## What we learned

Lack of API availability for pharmacies like CVS and Walgreens made it difficult to gather data for their stock and prices. So, we had to gather our own data looking through their websites to check the prices and stock of each of the medicines we wanted PharmReach to show in this early stage.

## PharmReach potential

Expanding the scope–right now it is limited to a small number of pharmacies, so adding more into our dataset would be the next step as it has limited use.
