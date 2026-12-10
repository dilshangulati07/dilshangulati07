<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Dilshan Gulati. I build web apps, 3D tools and a voice assistant that runs on my own PC. Final-year IT student in Bangkok." width="100%">
</picture>

Hi, I'm Dilshan. I'm a final-year IT student in Bangkok. I like projects where the details have to be right: real PC parts that must fit together, real train fares and timetables, real cafés with real opening hours. When my apps can't check something, they say so instead of guessing.

**Try them live:** [Thai Trips](https://thai-trips.pages.dev) · [Stay Thailand](https://stay-thailand.pages.dev) · [Metro Buddy](https://metro-buddy.pages.dev) · [Kafé Thailand](https://kafe-thailand.pages.dev) · [Rigsmith](https://rigsmith.pages.dev)

Portfolio: https://dilshangulati.pages.dev

## Projects

<table>
  <tr>
    <td width="56%" valign="middle">
      <a href="https://thai-trips.pages.dev"><img src="assets/thai-trips.jpg" alt="Thai Trips, Bangkok to Chiang Mai: fastest, cheapest and most comfortable options and train tickets with running days and fares" width="100%"></a>
    </td>
    <td width="44%" valign="middle">
      <h3>Thai Trips</h3>
      <p>Every way to get between two places in Thailand: trains with the days they run, every bus class, minivans, shuttles, boats to the islands and private cars, with times and prices. Search any district, town, beach or island.</p>
      <p><b>5,169</b> places · <b>77</b> provinces · <b>61</b> trains, weekend-only ones marked</p>
      <p><code>JavaScript</code> <code>Wikidata</code> <code>Cloudflare Pages</code></p>
      <p><a href="https://thai-trips.pages.dev">Live demo</a> · <a href="https://github.com/dilshangulati07/thai-trips">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="44%" valign="middle">
      <h3>Rigsmith</h3>
      <p>A 3D PC builder in the browser. Pick parts and it checks straight away whether they fit. Then build the PC by hand, cables included, or press Auto-build and watch it assemble and power on.</p>
      <p><b>342</b> real parts · <b>9</b> categories · a rule-based compatibility engine</p>
      <p><code>JavaScript</code> <code>three.js</code> <code>Cloudflare D1</code></p>
      <p><a href="https://rigsmith.pages.dev">Live demo</a> · <a href="https://github.com/dilshangulati07/rigsmith">Code</a></p>
    </td>
    <td width="56%" valign="middle">
      <a href="https://rigsmith.pages.dev"><img src="assets/rigsmith.jpg" alt="Rigsmith home page: a white PC build rendered live in 3D" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td width="56%" valign="middle">
      <a href="https://metro-buddy.pages.dev"><img src="assets/metro-buddy.png" alt="Metro Buddy route from Siam to Suvarnabhumi with platforms and fares" width="100%"></a>
    </td>
    <td width="44%" valign="middle">
      <h3>Metro Buddy</h3>
      <p>A route finder for Bangkok's trains. It gives the fastest route, the platform for every ride and the fare for adults, students and seniors, in English or Thai. Places too far from a station get the nearest station plus a taxi for the last part.</p>
      <p><b>10</b> lines · <b>195</b> stations · Dijkstra's algorithm · <b>102</b> tests</p>
      <p><code>JavaScript</code> <code>SVG</code> <code>Cloudflare D1</code></p>
      <p><a href="https://metro-buddy.pages.dev">Live demo</a> · <a href="https://github.com/dilshangulati07/metro-buddy">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="44%" valign="middle">
      <h3>Kafé Thailand</h3>
      <p>Pick a mood and an area anywhere in Thailand and it ranks cafés that match, with a reason for each one. It also has a chat "barista", a map and a café crawl planner, in English and Thai.</p>
      <p><b>2,038</b> cafés · <b>86</b> areas · <b>197</b> hand-picked</p>
      <p><code>JavaScript</code> <code>Leaflet</code> <code>Cloudflare D1</code></p>
      <p><a href="https://kafe-thailand.pages.dev">Live demo</a> · <a href="https://github.com/dilshangulati07/kafe-thailand">Code</a></p>
    </td>
    <td width="56%" valign="middle">
      <a href="https://kafe-thailand.pages.dev"><img src="assets/kafe-thailand.png" alt="Kafé Thailand home page with two illustrated coffee cups" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td width="56%" valign="middle">
      <a href="https://stay-thailand.pages.dev"><img src="assets/stay-thailand.jpg" alt="Stay Thailand results for a river view and a pool: hotels as key tags with a match percentage, views, floors and the nearest BTS station" width="100%"></a>
    </td>
    <td width="44%" valign="middle">
      <h3>Stay Thailand</h3>
      <p>A hotel finder that matches the room to the trip: river, garden, city or sea view, pool, rooftop, high floors, budget and a short walk to BTS or MRT. It links to live prices and writes a room-request note for the hotel in English and Thai.</p>
      <p><b>86</b> hand-picked hotels · <b>3,141</b> more on the map · <b>17</b> room wishes</p>
      <p><code>JavaScript</code> <code>Leaflet</code> <code>Wikidata</code> <code>Cloudflare Pages</code></p>
      <p><a href="https://stay-thailand.pages.dev">Live demo</a> · <a href="https://github.com/dilshangulati07/stay-thailand">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="44%" valign="middle">
      <h3>Velos</h3>
      <p>A voice assistant that runs completely on my own PC, with a local AI model on the graphics card. My phone and laptop connect to it, so I can control the PC and run coding sessions from anywhere.</p>
      <p><b>877</b> tests · memory cut from <b>1.9 GB</b> to <b>~260 MB</b> · no paid APIs</p>
      <p><code>Python</code> <code>FastAPI</code> <code>Ollama</code> <code>faster-whisper</code> <code>Piper</code></p>
      <p><sub>Private repository</sub></p>
    </td>
    <td width="56%" valign="middle" align="center">
      <img src="assets/velos-phone.png" alt="Velos phone app home screen with PC status, quick actions and routines" width="220">
    </td>
  </tr>
</table>

My web apps share one backend I wrote: a Cloudflare D1 database and a private admin dashboard where I edit the data, approve community posts, see analytics and publish changes back to GitHub in one click.

Thai Trips, Metro Buddy, Kafé Thailand and Stay Thailand link to each other: a trip through Bangkok suggests the BTS and MRT route, the destination suggests cafés and hotels nearby, and every hotel links to cafés around it and the train route there.

I also work on **Whispers of the River**, a first-person horror game in Godot 4, as part of a team.

## How I build

- **Honest data.** Fares are labelled *official*, *checked* or *estimate*. Prices say "reference price, not live". A spec nobody could confirm stays empty and is never guessed.
- **Plain web platform first.** Four of my apps are plain HTML, CSS and JavaScript, with no framework and no build step. They load fast and are easy to read.
- **Tested.** pytest for Velos, plus Node scripts and headless Chrome for the web apps.
- **For everyone.** Mobile first, keyboard friendly, WCAG AA contrast, reduced-motion support, and Thai and English.

## What I use

| Area | Tools |
|---|---|
| **Web** | HTML · CSS · JavaScript (ES modules) · SVG · Leaflet · Cloudflare Pages and Functions · D1 (SQL) |
| **3D and games** | three.js · Godot 4 · GDScript |
| **Python and AI** | Python · FastAPI · pytest · Ollama · faster-whisper · Piper |
| **Tools** | Git · GitHub · Node.js · Tailscale |
