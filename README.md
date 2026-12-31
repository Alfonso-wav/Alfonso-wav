# Alfonso Massaguer

Data person in Madrid. I get data from wherever it lives (APIs, websites, server logs, academic
datasets), put it in a database and build an interface on top that people can understand. Now and then
I also make a video game.

## Traffic panel: who visits your website, according to your own server

[![Traffic panel showing a month of datardos.com visitors on a world map](assets/panel-trafico-30d.png)](https://github.com/Alfonso-wav/panel-trafico)

A real-time panel that reads the logs your server already writes (Caddy, nginx or Apache). It adds no
JavaScript to your pages, and geolocation runs on your own disk.

- Visitors, sessions, paths, countries and network operators, with a live world map.
- Tells people, bots and scanners apart. Anyone requesting trap paths such as `.env` or `wp-login.php` can
  end up on a blocklist and get a 403.
- CPU, memory, disk and network usage of the machine.
- A single dependency, a container of about 60 MB and no database.

[Code and setup](https://github.com/Alfonso-wav/panel-trafico) · Python, JavaScript, Docker · MIT

### The version I run on datardos.com

[![The data journey: from the sources to the website, through each server](assets/panel-viaje-del-dato.png)](assets/panel-viaje-del-dato.png)

The screenshots come from my own installation, with real data. It grew out of the same panel and has parts
that are not in the public repository yet:

- **The data journey**: the path each piece of data takes, from its source to whoever looks at it. Each box
  lights up according to what it did in the last minute.
- **Servers**: CPU, memory, disk, containers, scheduled tasks and backups for each machine.
- **Sources**: which data ingestion jobs are running well and which have failed.
- **Marketing**: funnels, channels and user paths, using my own beacon on the pages.

## Mapardo: public data from all over the world on one map

[![Population density by municipality, in amber, blended with satellite imagery on the Mapardo globe](assets/mapardo-ambar.jpg)](https://datardos.com/mapa/)

130 sources that start out separate, each with its own format and codes, joined by territory and date:
population, income, unemployment, housing, elections, climate, air quality, traffic, prices… A globe with
234 countries and territories and more than 170,000 municipalities and, in Spain, detail down to the
census tract.

- **Background**: satellite imagery, terrain, rivers, lakes and mountains for the whole world. In several
  countries you can zoom in to street level. Borders can be turned off.
- **Teletext**: headlines written from the data itself using templates, each tagged with its location.
  Updated daily.
- **[Lab](https://datardos.com/laboratorio/)**: which measures move together, and how much of that could be
  chance.

[Open the map](https://datardos.com/mapa/) · [Code and sources](https://github.com/Alfonso-wav/mapardo-abierto) · Python, PostgreSQL, ClickHouse, Prefect, WebGL

## El Cuarto de Abajo (The Room Below): minesweeper in the dark

[![Merma, a gaunt miner in a brass helmet, peering out from behind a broken floorboard](assets/merma-anime.jpg)](https://github.com/Alfonso-wav/games)

A 3D, third-person minesweeper, still in development. You are Tento, a mole with a limp who pays off his
debt by clearing the mined basement floor of a betting house with a stick.

The image is from an anime short set in the same story, made with generative AI on my own PC. This is Merma,
a man ten centimetres tall who lives under the floorboards and is about to run into Tento.

[Code, art and design](https://github.com/Alfonso-wav/games) · Godot 4.8, Blender, GIMP, ComfyUI

## Periégesis: Greek myth, place by place

[![Periégesis map at the generation of the Trojan War](assets/greek_myth_map.png)](https://alfonso-wav.github.io/greek_myth_map/)

~9,000 entities and ~32,000 relationships from Greek mythology in SQLite, built from open academic
datasets (MANTO, Pleiades, ToposText). Every claim carries its citation, linked to Perseus, and when two
sources place the same event in different locations, both are kept. The website moves the map generation by
generation: at +2, the Trojan War stands on its own.

[![Periégesis relationship view centred on Heracles](assets/greek_myth_relaciones.png)](https://alfonso-wav.github.io/greek_myth_map/#v=red)

The relationship view puts one figure in the centre, surrounded by everyone the sources connect them to:
parents, partners, offspring, victims. Each line sums up how many sources support it, and the ones in red
are those where sources disagree about who the father was or who killed whom.

[Open the map](https://alfonso-wav.github.io/greek_myth_map/) · [See the relationships](https://alfonso-wav.github.io/greek_myth_map/#v=red) · [Code](https://github.com/Alfonso-wav/greek_myth_map) · Python, SQLite, Leaflet

## Learning apps

<table>
<tr>
<td width="50%" valign="top">

[![Ruso diario](assets/ruso-diario.png)](https://alfonso-wav.github.io/ruso-diario/)

**[Ruso diario](https://alfonso-wav.github.io/ruso-diario/)** (Daily Russian) — Learn to read Russian in
10 minutes a day: alphabet, sessions with exercises, Cyrillic keyboard and spaced repetition with FSRS.

</td>
<td width="50%" valign="top">

[![Aprender a dibujar](assets/aprender-a-dibujar.png)](https://alfonso-wav.github.io/aprender-a-dibujar/)

**[Aprender a dibujar](https://alfonso-wav.github.io/aprender-a-dibujar/)** (Learn to Draw) — 29 lessons
for a tablet and stylus, from the first line to drawing heads with the Loomis method. Works offline.

</td>
</tr>
</table>

And [Ganchillo desde cero](https://alfonso-wav.github.io/croche/) (Crochet from Scratch): 16 lessons from
the chain stitch to amigurumi, with a row counter and a swamp theme.

## More projects

- **[Gears](https://alfonso-wav.github.io/gears/)** — A computer taken apart piece by piece in 3D, from the
  case down to the silicon crystal. [Code](https://github.com/Alfonso-wav/gears).
- **[Megatabla 29N](https://alfonso-wav.github.io/megatabla-29n/)** — What each Spanish party proposes for the
  29 November election, topic by topic, with links to the page in its official manifesto.
  [Code](https://github.com/Alfonso-wav/megatabla-29n).
- **[Cryptopo](https://github.com/Alfonso-wav/newchord)** — Voice, video and screen sharing between
  browsers, P2P and end-to-end encrypted. Go and WebRTC.
- **[k0ver](https://github.com/Alfonso-wav/k0ver)** — Desktop client for YouTube Music with a visualizer.
  Electron.
- **[Compra](https://github.com/Alfonso-wav/compra)** — Weekly menu, shopping list and pantry, with a browser
  extension that fills your cart at Mercadona, a Spanish supermarket.
- **[Otis](https://github.com/Alfonso-wav/otis)** — Pokédex, team builder and battle simulator with real
  damage calculation. Go + TypeScript, desktop and Android.
- **[Audio visualizer](https://github.com/Alfonso-wav/audio_viz2)** — Audio visualizers from a YouTube link,
  with live preview and MP4 export. FastAPI, Celery, React, p5.js.
- **[Web scraper + SQL dashboard](https://github.com/Alfonso-wav/web-scraper-sql-dashboard)** — Scraping
  Amazon and El Corte Inglés with Playwright, PostgreSQL and a dashboard with a SQL editor.
- **[Mental health Spain](https://github.com/linama2593/mental_health_spain)** — Depression and anxiety risk
  based on Spain's National Health Survey. Team project.

## What I work with

Python, SQL (PostgreSQL, ClickHouse, SQLite), Prefect, Docker, pandas, scikit-learn, Playwright, Go,
TypeScript, and plain JavaScript when no framework is needed. Godot and Blender for the game. I'm drawn to
audio, video games and environmental data: if you have a project where data meets any of those worlds, get
in touch.

[LinkedIn](https://www.linkedin.com/in/alfonso-massaguer) · [X @alfonso_wav](https://x.com/alfonso_wav) · 🐊
