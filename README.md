# Cacas en Zarautz

Un videojuego sencillo para móvil: tienes 60 segundos para recoger todas las cacas que puedas en la playa de Zarautz (Gipuzkoa).

**Jugar:** https://matozqui.github.io/cacas-zarautz/

## Cómo se juega

- En el móvil, arrastra el dedo por la pantalla para moverte. En el ordenador, usa las flechas o WASD.
- Pasa por encima de una caca para recogerla: suma 1 punto.
- La caca dorada vale 5 puntos.
- De vez en cuando sale un helado: vale 10 puntos, pero se derrite en 5 segundos.
- Si chocas con un perro, te ladra y pierdes 2 puntos.
- Si te pilla un cangrejo, pierdes 3 puntos.
- Tu récord se guarda en tu propio navegador.

## Ranking

Al acabar, cada persona puede enviar su nombre y su puntuación. Los datos se guardan en Firebase Realtime Database (plan gratuito):

1. Crea un proyecto y una Realtime Database en https://console.firebase.google.com
2. En la pestaña **Reglas**, pega el contenido de `reglas-firebase.json` y publica.
3. Copia la dirección de la base de datos en `RANKING_URL`, dentro de `index.html`.

Para borrar una puntuación, entra en la pestaña **Datos** y elimina la entrada dentro de `ranking`.

## Cómo modificarlo

Todo el juego está en `index.html`, sin nada que instalar. Al principio del código hay un bloque llamado `AJUSTES` con la duración, la velocidad, el número de perros y los puntos.

Hecho con ayuda de IA (Claude).
