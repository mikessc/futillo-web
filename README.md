# Futillo — sitio web

Sitio estático (HTML + CSS, sin build) publicado con GitHub Pages en https://futillo.com.

Para ver cambios: edite `index.html` o `styles.css`, haga commit y push a `main`. GitHub Pages lo publica en uno o dos minutos.

## Cambiar links y datos

Todo está en `index.html`. Use **Buscar y reemplazar** (Ctrl+H) en todo el archivo.

**Redes** — Instagram, Facebook y YouTube aparecen dos veces (redes flotantes y footer), y YouTube también en "En vivo". Para cambiar uno, busque su dirección actual y reemplácela.

**Horario** — en el footer, busque `Lunes a viernes` y cámbielo ahí mismo.

**Reservas** — los 3 botones de reservar apuntan a Play to Win. Si cambia el link, busque `playtowincr.com/reservar` y reemplácelo.

**Waze** — en el footer, busque `waze.com/ul?ll=` (usa las coordenadas de la cancha). Para cambiarlas,
copie las de Google Maps (mantener presionado el pin) y use

```
https://www.waze.com/ul?ll=LATITUD,LONGITUD&navigate=yes
```

**Google Maps** — en el footer, busque `maps.app.goo.gl` y reemplace el link (en Google Maps: Compartir → Copiar vínculo).

## Transmisión en vivo

En la sección "En vivo", reemplace el bloque `<div class="live__screen">…</div>` por el `<iframe>` que da YouTube (Compartir → Insertar) cuando haya transmisión.

## Imágenes

Van en `assets/`, con los mismos nombres que usa `index.html`. Si cambia una foto, mantenga el nombre del archivo.

## Google Analytics

El ID (`G-08QBKZS7Q0`) está al inicio de `index.html`. Además de las visitas, se registran los clics `reservar`, `whatsapp` y `como_llegar`. Dependen del dominio del link: si cambia el sitio de reservas o de mapas, actualice también la lista `EVENTOS` en el script de `index.html`.
