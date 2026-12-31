# Alfonso Massaguer

Datero en Madrid. Saco datos de donde estén (APIs, webs, registros de un servidor, datasets
académicos), los meto en una base de datos y les pongo encima una interfaz que se entienda. A ratos,
también hago un videojuego.

## Panel de tráfico: quién entra en tu web, según tu propio servidor

[![Panel de tráfico con un mes de visitantes de datardos.com en un mapamundi](assets/panel-trafico-30d.png)](https://github.com/Alfonso-wav/panel-trafico)

Un panel en tiempo real que lee los registros que tu servidor ya escribe (Caddy, nginx o Apache). No añade
JavaScript a tus páginas y la geolocalización se hace en tu propio disco.

- Visitantes, sesiones, rutas, países y operadores, con un mapamundi en vivo.
- Separa personas, bots y escáneres. Si alguien pide rutas trampa como `.env` o `wp-login.php`, puede
  acabar en una lista negra y recibir un 403.
- CPU, memoria, disco y red de la máquina.
- Una sola dependencia, un contenedor de unos 60 MB y sin base de datos.

[Código e instalación](https://github.com/Alfonso-wav/panel-trafico) · Python, JavaScript, Docker · MIT

### La versión que uso en datardos.com

[![Pestaña de marketing: sesiones por producto, embudo y canales](assets/panel-marketing.png)](assets/panel-marketing.png)

Las capturas son de mi instalación, con tráfico real. Ha crecido a partir del mismo panel y tiene tres
partes que todavía no están en el repositorio público:

- **Marketing**: embudos, canales, recorridos y retención, con una baliza propia en las páginas.
- **Servidores**: el estado de cada máquina y un esquema que se ilumina con lo que hace cada pieza en el
  último minuto. Avisa si aparece o desaparece algo que no estaba previsto.
- **Fuentes**: qué ingestas de datos van bien y cuáles han fallado.

## Mapardo: datos públicos de todo el mundo en un mapa

[![Densidad de población de los municipios de todo el mundo en el globo de Mapardo](assets/mapardo-densidad.jpg)](https://mapa.datardos.com)

130 fuentes que nacen separadas, cada una con su formato y sus códigos, cruzadas por territorio y fecha:
población, renta, paro, vivienda, elecciones, clima, calidad del aire, tráfico, precios… Un globo con 234
países y territorios y más de 170.000 municipios, y en España, hasta la sección censal.

[![El globo de Mapardo con el satélite y el relieve sombreado](assets/mapardo-satelite.jpg)](https://mapa.datardos.com)

- **Fondo**: satélite, relieve, ríos, lagos y montañas de todo el mundo. En varios países, al acercarse,
  se ven las calles. Las fronteras se pueden quitar.
- **Teletexto**: titulares redactados con plantillas a partir de los propios datos, cada uno con su lugar.
  Se renueva cada día.
- **[Laboratorio](https://datardos.com/laboratorio/)**: qué medidas se mueven juntas y cuánto puede ser
  casualidad.

[Abrir el mapa](https://mapa.datardos.com) · [Código y fuentes](https://github.com/Alfonso-wav/mapardo-abierto) · Python, PostgreSQL, ClickHouse, Prefect, WebGL

## El Cuarto de Abajo: un buscaminas a oscuras

[![Tento, un topo cojo, en el estudio de la casa a la luz de una lámpara](assets/cuarto-de-abajo.jpg)](https://github.com/Alfonso-wav/games)

Buscaminas en 3D y en tercera persona. Eres Tento, un topo cojo que paga su deuda despejando a golpe de
vara el suelo minado del sótano de una casa de apuestas. Está en desarrollo; las imágenes son de un paseo
por la casa renderizado con trazado de rayos.

[![Tento aparece en la puerta de la casa](assets/cuarto-de-abajo-puerta.jpg)](https://github.com/Alfonso-wav/games)

[Código, arte y diseño](https://github.com/Alfonso-wav/games) · Godot 4.8, Blender, GIMP

## Periégesis: el mito griego, lugar por lugar

[![Mapa de Periégesis en la generación de la Guerra de Troya](assets/greek_myth_map.png)](https://alfonso-wav.github.io/greek_myth_map/)

~9.000 entidades y ~32.000 relaciones de la mitología griega en SQLite, construidas a partir de
datasets académicos abiertos (MANTO, Pleiades, ToposText). Cada afirmación lleva su cita enlazada a
Perseus, y cuando dos fuentes sitúan el mismo hecho en sitios distintos se guardan las dos. La web
mueve el mapa generación a generación: en la +2 queda aislada la guerra de Troya.

[![Vista de relaciones de Periégesis centrada en Heracles](assets/greek_myth_relaciones.png)](https://alfonso-wav.github.io/greek_myth_map/#v=red)

La vista de relaciones pone una figura en el centro y la rodea de todas aquellas con las que la
relacionan las fuentes: progenitores, parejas, descendencia, víctimas. Cada línea resume cuántas
fuentes lo afirman, y en rojo van las que se contradicen sobre quién es el padre o quién mató a
quién.

[Abrir el mapa](https://alfonso-wav.github.io/greek_myth_map/) · [Ver las relaciones](https://alfonso-wav.github.io/greek_myth_map/#v=red) · [Código](https://github.com/Alfonso-wav/greek_myth_map) · Python, SQLite, Leaflet

## Apps para aprender

<table>
<tr>
<td width="50%" valign="top">

[![Ruso diario](assets/ruso-diario.png)](https://alfonso-wav.github.io/ruso-diario/)

**[Ruso diario](https://alfonso-wav.github.io/ruso-diario/)** — Leer ruso en 10 minutos al día:
alfabeto, sesiones con ejercicios, teclado cirílico y repaso espaciado con FSRS.

</td>
<td width="50%" valign="top">

[![Aprender a dibujar](assets/aprender-a-dibujar.png)](https://alfonso-wav.github.io/aprender-a-dibujar/)

**[Aprender a dibujar](https://alfonso-wav.github.io/aprender-a-dibujar/)** — 29 lecciones para
tablet con lápiz, de la primera línea a la cabeza con el método Loomis. Funciona sin conexión.

</td>
</tr>
</table>

Y [Ganchillo desde cero](https://alfonso-wav.github.io/croche/): 16 lecciones de la cadeneta al
amigurumi, con contador de filas y un tema pantano.

## Más proyectos

- **[Gears](https://alfonso-wav.github.io/gears/)** — Un ordenador desmontado pieza a pieza en 3D, desde
  la caja hasta el cristal de silicio. [Código](https://github.com/Alfonso-wav/gears).
- **[Megatabla 29N](https://alfonso-wav.github.io/megatabla-29n/)** — Qué propone cada partido, materia por
  materia, con enlace a la página del programa oficial. [Código](https://github.com/Alfonso-wav/megatabla-29n).
- **[Cryptopo](https://github.com/Alfonso-wav/newchord)** — Voz, cámara y pantalla compartida entre
  navegadores, P2P y con cifrado de extremo a extremo. Go y WebRTC.
- **[k0ver](https://github.com/Alfonso-wav/k0ver)** — Cliente de escritorio para YouTube Music con
  visualizador. Electron.
- **[Compra](https://github.com/Alfonso-wav/compra)** — Menú semanal, lista de la compra y despensa, con
  una extensión que llena el carro de Mercadona.
- **[Otis](https://github.com/Alfonso-wav/otis)** — Pokédex, constructor de equipos y simulador de
  combates con cálculo de daño real. Go + TypeScript, escritorio y Android.
- **[Audio visualizer](https://github.com/Alfonso-wav/audio_viz2)** — Visualizadores de audio a
  partir de un enlace de YouTube, con vista previa en vivo y exportación a MP4. FastAPI, Celery, React, p5.js.
- **[Web scraper + SQL dashboard](https://github.com/Alfonso-wav/web-scraper-sql-dashboard)** —
  Scraping de Amazon y El Corte Inglés con Playwright, PostgreSQL y un dashboard con editor SQL.
- **[Mental health Spain](https://github.com/linama2593/mental_health_spain)** — Riesgo de
  depresión y ansiedad a partir de la Encuesta Nacional de Salud. En equipo.

## Con qué trabajo

Python, SQL (PostgreSQL, ClickHouse, SQLite), Prefect, Docker, pandas, scikit-learn, Playwright, Go,
TypeScript y JavaScript sin framework cuando basta. Godot y Blender para el juego. Me tiran el audio, los videojuegos y los datos medioambientales: si tienes
un proyecto donde los datos se cruzan con alguno de esos mundos, escríbeme.

[LinkedIn](https://www.linkedin.com/in/alfonso-massaguer) · [X @alfonso_wav](https://x.com/alfonso_wav) · 🐊
