# ✈️ ChaloYatra — Travel Planning OS

ChaloYatra is a polished, responsive travel planning web product built with HTML, CSS and vanilla JavaScript.

It combines destination discovery, trip planning, route visualization, live weather context, transport planning, itineraries, stays, budgets, packing and a local trip library in one travel-focused experience.

**Live demo:** https://mahitech580.github.io/ChaloYatra/

---

# Product experience

ChaloYatra is organized as a focused eight-section product experience:

```text
Home → Explore → Plan → Travel → Itinerary → Budget & Pack → Trips → Settings
```

The home experience acts as the visual entry point and dashboard. Related tools are grouped into focused product areas instead of scattering the workspace across many standalone pages.

The visual direction combines cinematic travel photography, smoke/charcoal surfaces, readable black/white theme text, controlled rainbow accents, deep red and green actions, image motion, hover depth and soft transitions.

## Live Travel Intelligence

The Live Travel section adds real external travel context:

- Current destination weather
- Apparent temperature
- Humidity
- Wind
- Precipitation
- Destination local time
- Five-day outlook
- Rain probability
- City/location lookup
- Interactive map
- Origin and destination markers
- Road-route geometry
- Approximate road distance
- Approximate road routing duration

Open-Meteo documents continuously updated forecast data and current conditions based on 15-minute weather model data. Location search is provided by its geocoding endpoint.

Leaflet provides the interactive map, while OSRM's route service provides route geometry, distance and duration from coordinates.

## Live data vs booking data

Live:

- Weather
- Local time
- Geocoding
- Road-route geometry
- Road distance and route duration

Not live:

- Flight seat inventory
- Railway seat inventory
- Bus seat inventory
- Hotel room inventory
- Live hotel pricing
- Payment processing

Transport and accommodation amounts elsewhere in the app remain planning estimates unless a licensed live provider API is added.

## Visual system

The production redesign intentionally moves away from a teal-heavy generic dashboard.

Primary palette:

~~~text
Smoke black / charcoal
Deep red
Travel green
Soft white
Muted gray
~~~

The colors are used across the hero, section titles, cards, CTA buttons, active states, live indicators, progress UI and map markers.

## Features

### 🌍 Discover
- Search and filter destinations
- Remote travel imagery
- Destination context
- One-click planning

### 🗺️ Planner
- Origin and destination
- Dates
- Travelers
- Transport
- Stay style
- Trip style
- Indicative budget estimate

### 📊 Command Center
- Trip route
- Countdown
- Budget
- Transport
- Readiness
- Itinerary progress
- Packing progress
- Next action
- Summary export

### 🚆 Transport Hub
Flight, Train, Bus, Cab, Metro, Auto, Ferry, Mixed and Self Drive.

### 📅 Itinerary Studio
Destination templates plus a day-by-day custom schedule. Activity days adapt to the selected trip dates, and each saved activity can be edited or removed. Refreshing itinerary suggestions preserves custom activities.

### 🏨 Stay Finder
Sample accommodation cards searchable by destination and stay style.

### 💰 Budget Studio
Visual categories for transportation, stay, food, local transport and activities with adjustable reserves.

### 🎒 Packing Studio
Checklist completion and reset support.

### 🧳 My Trips
Local saved trip library with load/delete actions and statistics.

### ⚙️ Settings
Workspace preferences, theme switching, JSON export and local reset.

## Remote imagery

Destination cards use remote Unsplash imagery for a richer travel-site presentation. Unsplash publishes free-to-use photography under its Unsplash License.

Images are lazy loaded on destination cards.

## Maps and service policies

ChaloYatra uses OpenStreetMap tiles and displays attribution in the map control. OpenStreetMap states that its public tile servers are best-effort and subject to usage requirements.

The implementation deliberately does not use the public Nominatim client-side autocomplete endpoint. Nominatim's published policy forbids client-side autocomplete and asks applications to respect request limits and caching requirements.

Live responses are cached in sessionStorage for ten minutes to reduce repeated calls.

## Local-first architecture

Core application state is stored in browser LocalStorage under:

~~~text
trippilot_v2
~~~

Live API responses use a separate sessionStorage cache.

## Responsive design

ChaloYatra is tuned for desktop, laptop, tablet and mobile layouts, including the live weather panel and interactive map.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- LocalStorage
- SessionStorage
- Leaflet 1.9.4
- Open-Meteo
- OSRM
- OpenStreetMap tiles
- Boxicons
- Google Fonts — Poppins
- Unsplash imagery

## Project structure

~~~text
ChaloYatra/
├── index.html
├── style.css
├── script.js
└── README.md
~~~

## GitHub Pages

Recommended setup:

~~~text
Repository → Settings → Pages → Deploy from branch → main
~~~

## Data and privacy

The main planning state remains inside the browser. Live features make external requests for the searched destination and geographic coordinates.

Do not enter confidential or personal information into the live destination search field.

## Travel-data disclaimer

Live weather and route information can change. Road routing is a map-routing reference, not live traffic intelligence.

Before making actual travel arrangements, verify current schedules, fares, availability, weather warnings and provider policies with the relevant official provider.

## Future product directions

- Licensed live flight and rail APIs
- Hotel availability and pricing
- Currency conversion
- Attractions and nearby places
- Weather alerts
- Calendar integration
- Cloud accounts
- Authentication
- PDF itinerary generation
- AI itinerary generation
- Notifications and reminders

## Author

### K. Sai Mahendra

GitHub: https://github.com/mahitech580

LinkedIn: https://www.linkedin.com/in/mahendra-sai-kondaveeti-93438b279/

## License

This project is intended for learning, personal development and portfolio demonstration. Third-party libraries, imagery, map data and external services remain subject to their respective licenses and terms.

## ⭐ Project summary

~~~text
🌍 Destination Discovery
✈️ Trip Planner
🔴🟢 Live Travel Intelligence
🌦️ Current Weather
🕒 Destination Local Time
🗺️ Interactive Route Map
🚆 Transport Hub
📅 Itinerary Studio
🏨 Stay Finder
💰 Budget Studio
🎒 Packing Studio
🧳 My Trips
⚙️ Settings
🌙 Dark / Light Theme
💾 Local Persistence
📤 Trip Summary Export
📦 JSON Data Export
📱 Responsive UI
~~~

**Plan smarter. Travel better. ✈️**

## 🔐 Local Login & Registration

ChaloYatra now opens with an animated account gate for **Sign in** and **Create account**.

### How it works on GitHub Pages

The account layer is intentionally browser-local so it works on a static GitHub Pages deployment without Python, SQL or a hosted backend.

- Accounts are stored locally under the backward-compatible key `trippilot_accounts_v1`.
- Passwords are hashed with the Web Crypto API when available.
- The signed-in session can be kept in local storage or session storage.
- A small sign-out control is available after login.
- Existing saved planner data (`trippilot_v2`) remains separate from authentication data.
- No payment, email-verification or server-side account service is simulated.

This is a **portfolio/demo authentication layer**, not server-side security. A production application that needs real account security should move authentication, password storage and session management to a trusted backend.

## 🧳 Travel Desk

ChaloYatra includes a dedicated Travel Desk for planning across:
- Flights
- Hotels
- Trains
- Buses
- Cabs
- Activities
- Holiday packages
- Travel insurance
- Currency conversion

The experience uses familiar online travel-planning patterns: service tabs, structured search forms, recent searches, realistic provider hand-offs and a clear separation between planning data and actual booking inventory.

### Live hand-off model

For booking categories, ChaloYatra prepares the search context and opens a current external provider surface. ChaloYatra does not simulate live seat or room inventory and does not collect payment details.

### Live currency

Travel Desk currency conversion uses Frankfurter's public exchange-rate API.

Reference: https://frankfurter.dev/

### Live air quality

Live Travel can also use Open-Meteo air-quality data for US AQI and particulate matter variables.

Reference: https://open-meteo.com/en/docs/air-quality-api

## 🖼️ Travel Inspiration

A visual inspiration layer has been added to make destination discovery feel closer to a modern travel product:

- Large destination hero cards
- Smaller visual destination cards
- One-click planning from inspiration
- Local saved-idea state
- Saved-idea counter
- Image hover motion and cinematic overlays

Destination imagery is loaded remotely and lazily.

## 🔁 Search persistence

Travel Desk searches can now retain their form values locally. Selecting a recent search can restore its search fields so the user can continue planning without rebuilding the form.

## 🖼️ Final visual layer

ChaloYatra uses destination, hospitality and landscape imagery as part of the interface. Smooth hover lift, image zoom, subtle glow, cinematic gradients and theme-aware contrast layers keep the presentation visual while preserving readable content.

## 🔧 Final QA hardening

The final pass also audits filled controls for text visibility. Green buttons and status surfaces use white labels/icons; red active controls use white labels in dark mode and black labels on pale-red surfaces in light mode. This prevents accent-on-accent combinations that can make text appear to disappear.

Live Travel now degrades gracefully when a weather, air-quality, routing, map-library or map-tile request fails. Weather data, route data and the visual route preview are independent, so one unavailable service does not blank the whole section.

## ✅ Final theme and reliability pass

The production visual system uses readable black/white theme text with smoke/charcoal surfaces and controlled rainbow editorial accents for travel-inspired motion. Rainbow color is used as a decorative and interactive layer rather than replacing primary text contrast.

Dark mode stays white-on-smoke. Light mode stays black-on-white. Hover states add animated rainbow edges, image lift/zoom, subtle glow and smooth motion while core actions retain clear red/green semantics.

The home hero keeps the travel photography visible while a theme-aware contrast layer protects headline and paragraph readability.

Remote destination photography is requested at high resolution, the inspiration gallery contains additional travel scenes, and image fallbacks prevent a failed remote image from breaking the layout.

The Travel Desk, live travel context, planner, itinerary, stays, budget, packing, saved trips, settings, theme switching and local reset remain part of the same GitHub Pages-friendly HTML/CSS/JavaScript application.


## 🖼️ Destination Studio & Stay Finder — final visual refresh

### Destination Studio

Destination Studio is now one clean, image-led destination gallery. It includes:

**Hyderabad · Mumbai · Bengaluru · Goa · Manali · Jaipur · Alappuzha · Delhi · Kochi · Udaipur · Rishikesh · Munnar · Hampi**

Every place has its own high-resolution travel photograph, category, location, short description, trip-length hint and a working **Plan** action. Hyderabad, Mumbai and Bengaluru are positioned first in the collection and receive stronger visual emphasis through the first three cards.

The destination search and travel-style filters remain fully interactive, so the refreshed gallery does not replace any planner behavior.

### Stay Finder

Stay Finder keeps the same planning workflow but uses a richer hospitality visual treatment. Sample stays cover coastal, mountain, heritage, waterfront, city and premium-room moods, with search and Budget / Comfort / Premium filtering.

### Image system

Destination, inspiration and stay imagery is requested at high resolution and loaded responsively/lazily. Failed remote image requests are protected by ChaloYatra's local visual fallback so an unavailable image does not break the page.

### Home hero

The home page uses a cinematic mountain-travel photograph with a separate overlay treatment for each theme. Dark mode keeps a deeper cinematic layer with white content. Light mode keeps the photograph visible and uses black content with a controlled translucent readability surface instead of washing the image into a white block.




## Brand compatibility

The product and GitHub repository are branded as **ChaloYatra**. Existing browser storage keys retain their historical `trippilot_*` names for backwards compatibility, so previously saved trips and browser-local accounts continue to be recognized after the rebrand. The GitHub Pages project URL now uses the renamed repository path: `https://mahitech580.github.io/ChaloYatra/`.

## Final production architecture

ChaloYatra's primary navigation remains exactly eight sections: **Home, Explore, Plan, Travel, Itinerary, Budget & Pack, Trips, Settings**. Travel Desk and the planner remain grouped inside those sections.

The application is static and GitHub Pages compatible. There is no backend or database. Planner data is stored under the legacy browser key `trippilot_v2`; Travel Desk recents, inspiration saves and live-service cache use separate `trippilot_*` storage keys. Authentication uses `trippilot_accounts_v1` and `trippilot_auth_v1` and is intentionally browser-local. Passwords are hashed with Web Crypto SHA-256 when available, but this remains portfolio/demo authentication rather than server-side security.

Travel Desk contains **Flights, Hotels, Trains, Buses, Cabs, Activities, Holiday packages, Travel Insurance and Currency**. Bus search includes From, To, date, travelers, bus type, save/restore recent searches, clearing recent searches and provider hand-off.

The transport planner supports **Flight, Train, Bus, Cab, Metro, Auto, Ferry, Mixed and Self Drive**. Destination Studio contains 13 destinations in one gallery with destination-specific imagery and a working Plan action. Stay Finder uses hospitality photography and supports Budget, Comfort and Premium styles.

Live Travel separates external-service failures: weather, air quality, routing and map rendering can fail independently. Weather can enter Preview Mode; route/map problems use an animated route-preview fallback so a failed live service does not replace unrelated planning data.

Settings Clear Data removes ChaloYatra planner/application stores, including `trippilot_v2`, `trippilot_desk_recent_v1`, `trippilot_inspiration_v1` and `trippilot_live_cache_v1`. It does not delete browser-local authentication records.

The main application header stays fixed above the scrolling content, including mobile navigation. CSS and JavaScript are cache-busted in the HTML so deployed browsers are less likely to reuse stale production assets.

## Limitations

Live weather, air quality, geocoding, routing, map tiles, exchange rates and remote photography depend on third-party network services and may be unavailable or rate-limited. Travel Desk previews are planning hand-offs; they do not represent guaranteed inventory, fares, seats, rooms or booking completion. Browser-local authentication is device/browser scoped and is not suitable for production account security.


## Historic-place section backgrounds

The final visual layer gives each of the eight primary sections a heritage-focused photographic backdrop. The image is kept behind a controlled dark/light readability overlay so section headings, labels, buttons and planning cards stay readable. Background movement is intentionally slow and is disabled under `prefers-reduced-motion`.

The selected landmark imagery references heritage travel scenes such as Charminar, Hawa Mahal/Jaipur architecture, Gateway of India, Mysore Palace, Hampi ruins, the Taj Mahal, Udaipur palace scenery and Hyderabad's historic architecture. The background images are remote Unsplash assets and use the same layout-safe image-failure approach as the other ChaloYatra photography.
