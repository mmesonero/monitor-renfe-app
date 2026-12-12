# Monitor Renfe: la interfaz

La pagina que se abre desde el bot de Telegram del [Monitor Renfe](https://github.com/mmesonero/monitor-renfe)
para crear una alerta de tren: origen, destino, dia y filtros.

Esta aqui, en un repo publico aparte, porque Telegram exige que una Mini App
se sirva por HTTPS desde una direccion publica, y GitHub Pages lo da gratis.

**No contiene ningun secreto.** Ni el token del bot, ni las alertas, ni los
chats autorizados: eso vive en el PC donde corre el monitor. Esta pagina solo
recoge lo que eliges y se lo devuelve a tu propio bot con `sendData`, que es
un canal de Telegram, no una peticion a ningun servidor de aqui.

- `index.html` — la interfaz entera, sin dependencias.
- `estaciones.json` — las 1.363 estaciones de Renfe, con su codigo, ordenadas
  por la prioridad que les da Renfe en su propio buscador. Se regenera desde
  el repo del monitor.
