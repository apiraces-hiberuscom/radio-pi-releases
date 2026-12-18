<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="radio-pi — tu propia radio 24/7 en YouTube con una Raspberry Pi" />

<br />
<br />

<a href="https://github.com/apiraces-hiberuscom/radio-pi-releases/releases/latest"><img src="https://img.shields.io/github/v/release/apiraces-hiberuscom/radio-pi-releases?style=for-the-badge&label=versi%C3%B3n&color=7C3AED&labelColor=0D1117" alt="Última versión" /></a>
<img src="https://img.shields.io/badge/Raspberry_Pi-5_%C2%B7_4-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white&labelColor=0D1117" alt="Raspberry Pi 5 o 4" />
<img src="https://img.shields.io/badge/YouTube-Live-FF0000?style=for-the-badge&logo=youtube&logoColor=white&labelColor=0D1117" alt="YouTube Live" />
<img src="https://img.shields.io/badge/instalaci%C3%B3n-1_comando-00C896?style=for-the-badge&logo=gnubash&logoColor=00C896&labelColor=0D1117" alt="Instalación en un comando" />

</div>

<br />

<img src="docs/assets/h-que-es.svg" width="100%" alt="01 // Qué es" />

**radio-pi** convierte una Raspberry Pi en una emisora que transmite **24 horas al día** a YouTube Live: tu música, un vídeo de fondo en bucle y el título de cada canción sobre la imagen.
Todo se maneja desde un **panel web** en el móvil o en el ordenador, y nunca hace falta tocar la terminal después de instalar.

<table>
  <tr>
    <td width="33%" valign="top"><b>🎚️ Emisión estable</b><br /><sub>FFmpeg con reconexión automática, audio normalizado a −14 LUFS y fundido entre canciones. Cambiar de canción, lista o vídeo no corta el directo.</sub></td>
    <td width="33%" valign="top"><b>📱 Panel para todo</b><br /><sub>Sube música y vídeos arrastrándolos, crea listas y horarios, mira el historial, las gráficas y los avisos. Funciona igual en el móvil.</sub></td>
    <td width="33%" valign="top"><b>🔒 Seguro por defecto</b><br /><sub>Solo se entra desde tu red de casa (detectada sola) o por Tailscale. La clave de YouTube no se puede leer desde el panel.</sub></td>
  </tr>
</table>

<br />

<img src="docs/assets/h-instalacion.svg" width="100%" alt="02 // Instalación" />

**Necesitas:** una Raspberry Pi 5 (o 4) con Raspberry Pi OS de 64 bits, conectada a Internet y con SSH. Entra por SSH y pega esto:

```bash
curl -fsSL https://github.com/apiraces-hiberuscom/radio-pi-releases/releases/latest/download/get.sh | sudo bash
```

<img src="docs/assets/terminal.svg" width="100%" alt="El instalador descarga la última versión, comprueba su SHA-256, instala todo y muestra la dirección del panel, el usuario y la contraseña" />

Al terminar te da la **dirección del panel, el usuario y la contraseña**. Desde ahí son tres pasos:

| | Dónde | Qué hacer |
|:-:|---|---|
| **1** | Música · Vídeo | Arrastra tus canciones y un vídeo de fondo |
| **2** | Ajustes | Pega la clave de emisión de YouTube y quita «Modo prueba» |
| **3** | Estado | Pulsa **▶ Iniciar** y ya estás en directo |

<details>
<summary><b>Instalar una versión concreta</b></summary>

```bash
curl -fsSL https://github.com/apiraces-hiberuscom/radio-pi-releases/releases/latest/download/get.sh | sudo RADIO_VERSION=2.0.0 bash
```
</details>

<br />

<img src="docs/assets/h-panel.svg" width="100%" alt="03 // El panel" />

<div align="center">
<img src="docs/screenshots/estado.png" width="100%" alt="Pestaña Estado: canción que suena, salud de la emisión, YouTube, conexión y temperatura" />
<br /><sub><b>Estado</b> · qué suena, la salud de la emisión y la cola</sub>
<br /><br />

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/musica.png" alt="Pestaña Música" /><br /><sub><b>Música</b> · subir, escuchar, etiquetar y ordenar</sub></td>
    <td width="50%"><img src="docs/screenshots/graficas.png" alt="Pestaña Gráficas" /><br /><sub><b>Gráficas</b> · rendimiento, audiencia y cortes</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/sistema.png" alt="Pestaña Sistema con aviso de versión nueva" /><br /><sub><b>Sistema</b> · versiones nuevas con un botón</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/movil.png" width="58%" alt="El panel en el móvil" /><br /><sub><b>En el móvil</b></sub></td>
  </tr>
</table>
</div>

<br />

<img src="docs/assets/h-funciones.svg" width="100%" alt="04 // Funciones" />

<div align="center">
<table>
  <tr><td align="center" width="170"><b><code>música</code></b></td>
    <td>Subida por arrastre · normalización −14 LUFS · etiquetas editables · desactivar sin borrar · cola «poner a continuación» · escuchar en el móvil</td></tr>
  <tr><td align="center"><b><code>programación</code></b></td>
    <td>Listas · orden aleatorio o fijo · franjas horarias por día y hora (también de madrugada) · cuñas cada N canciones · fundido entre canciones</td></tr>
  <tr><td align="center"><b><code>imagen</code></b></td>
    <td>Vídeo de fondo en bucle (mp4, mkv, mov, webm, gif) · rótulo «sonando ahora» configurable · cambio de vídeo en directo sin cortar</td></tr>
  <tr><td align="center"><b><code>vigilancia</code></b></td>
    <td>Avisos al móvil por ntfy o Telegram (caída, reinicios, lentitud, temperatura, disco, YouTube) · espectadores en directo · gráficas de 30 días · registro de cortes con su causa</td></tr>
  <tr><td align="center"><b><code>sistema</code></b></td>
    <td>Actualizaciones de radio-pi y del sistema desde el panel · copia de seguridad de la programación en GitHub · registros de cada servicio · reiniciar y apagar</td></tr>
</table>
</div>

<br />

<img src="docs/assets/h-como-funciona.svg" width="100%" alt="05 // Cómo funciona" />

```mermaid
flowchart LR
  subgraph Pi["🍓 Raspberry Pi"]
    direction LR
    M[("🎵 Música<br/>🎬 Vídeos")] --> P["radio-prepare<br/><sub>normaliza y convierte</sub>"]
    P --> E["radio-engine<br/><sub>programación, cola, fundidos</sub>"]
    E --> F["FFmpeg<br/><sub>H.264 + AAC</sub>"]
    W["Panel web<br/><sub>Flask + Svelte</sub>"] -. órdenes .-> E
    W -. ajustes .-> A["radio-admin<br/><sub>root, validado</sub>"]
  end
  F == RTMPS ==> YT["▶ YouTube Live"]
  U["📱 Tú, en casa<br/>o por Tailscale"] --> W
```

| En la Pi | Qué es |
|---|---|
| `/opt/radio/bin/` | Motor de emisión, preparación de medios, ayudantes y actualizador |
| `/opt/radio/panel/` | Panel: API en Flask (`app.py`) + interfaz ya compilada (`static/`) |
| `/mnt/radio/` | Tu música, vídeos, caché convertida, programación y registros |
| `/etc/radio/` | Clave de YouTube (solo root), contraseña del panel, calidad, origen de las actualizaciones |

<br />

<img src="docs/assets/h-actualizar.svg" width="100%" alt="06 // Actualizaciones" />

**Para quien tiene una radio:** Panel → **Sistema → Versión de radio-pi**. Se comprueba sola cada día y, cuando hay una versión nueva, enseña sus novedades y se instala con **un botón**. La música, los vídeos, las claves y la programación no se tocan.

Las novedades de cada versión están en [**Releases**](https://github.com/apiraces-hiberuscom/radio-pi-releases/releases) y en [`CHANGELOG.md`](CHANGELOG.md).

<br />

<img src="docs/assets/h-preguntas-pub.svg" width="100%" alt="07 // Preguntas" />

<details>
<summary><b>¿Puedo entrar al panel desde fuera de casa?</b></summary>
<br />
Sí, con Tailscale: ejecuta <code>sudo tailscale up</code> una vez en la Pi y abre el enlace para iniciar sesión. Instala Tailscale en el móvil con la misma cuenta. El panel te enseña la dirección en Sistema. Desde Internet sin Tailscale no se puede entrar a propósito.
</details>

<details>
<summary><b>Mi red no es 192.168.0.x, ¿funciona?</b></summary>
<br />
Sí. El panel detecta solo la red de la Pi, sea cual sea. Para fijarla a mano, pon <code>PANEL_LAN=192.168.1.0/24</code> en <code>/etc/radio/panel.env</code> y ejecuta <code>sudo systemctl restart radio-panel</code>.
</details>

<details>
<summary><b>¿Qué pasa si se va Internet o la luz?</b></summary>
<br />
Si se va Internet, la emisión se reconecta sola. Si se va la luz, al volver arranca sola si activaste «Arrancar automáticamente» en Ajustes. Los cortes quedan registrados en Gráficas, con su causa, y te llega un aviso al móvil si lo configuraste.
</details>

<details>
<summary><b>He olvidado la contraseña del panel</b></summary>
<br />
Por SSH: <code>sudo grep PASS /etc/radio/panel.env</code>. Para cambiarla, edita ese archivo y reinicia el panel con <code>sudo systemctl restart radio-panel</code>.
</details>

<details>
<summary><b>¿Qué guarda la copia de seguridad y qué no?</b></summary>
<br />
Guarda la programación: listas, horario, etiquetas, vídeo elegido y calidad. <b>No</b> guarda la música, los vídeos, la clave de YouTube, la contraseña del panel ni los tokens de avisos. Guarda la música y los vídeos en otro disco o en la nube.
</details>

<br />

<p align="center"><sub>📻 radio-pi · hecho con FFmpeg, Flask y Svelte · <code>on air since 2026</code></sub></p>
