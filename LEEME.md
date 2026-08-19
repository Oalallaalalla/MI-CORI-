# 💘 Juego para Yamile

Un juego de **4 niveles** que termina en una carta de amor con confeti. Suena **«Mi Persona Favorita» de Río Roma** (va incrustada en el archivo, no necesita internet).

Los niveles:

1. **Adivina nuestro momento** · adivina el momento contado con emojis
2. **Laberinto del amor** · arrastra el corazón hasta el otro sin tocar paredes
3. **Rasca y descubre** · rasca la tarjeta con el dedo para leer un mensaje
4. **Abre nuestro candado** · escribe un número especial para desbloquear la carta

Cada nivel superado desbloquea una "razón para amarte". Al final: carta escrita a máquina, confeti de corazones y 3 cupones de amor canjeables. Ningún reto se puede perder de verdad: siempre se puede reintentar.

## 🔒 El candado (nivel 4)

La clave ya está puesta: **1821** (sus cumpleaños, solo los días: 18 el tuyo y 21 el de ella). Aparece como una **adivinanza** ("dos días que mi corazón no olvida…") y hay un botón "pista" con una ayuda extra, pero ninguno dice los números para que ella los adivine. Si quieres cambiar algo, busca `candado:` en el Bloc de notas y edita `codigo`, `etiqueta` (la adivinanza) y `pista`.

Si Yamile falla 4 veces, aparece un botón "Ábrelo por mí" para que nunca se quede atorada.

## Personalizar el resto (opcional)

Todo está en el bloque `PERSONALIZA AQUÍ`, al inicio del `<script>`:

- `nombre` (ya está "mi FOSFORITO", su apodo) y `autor` (tu firma)
- `carta`: la carta final
- `razones`: las 4 razones (una por nivel)
- `emojis`: los momentos del nivel 1 (`ok` debe ser una de las `opciones`)
- `rasca.mensaje`: lo que se descubre al rascar
- `cupones`: los premios canjeables

## Cómo enviárselo

El archivo es **uno solo y ya trae la canción dentro**, así que funciona sin internet:

- **Por archivo (lo más fácil)**: mándale `index.html` por WhatsApp o correo. Lo abre y funciona todo, música incluida, aunque no tenga datos.
- **Por link**: súbelo a un hosting gratis (Netlify Drop, Vercel, Hostinger) y comparte la URL.

> La canción empieza cuando Yamile toca **"Empezar"** (los navegadores no dejan sonar audio hasta el primer toque). El botón 🔊 silencia y reactiva música y efectos.

## Nota técnica

El archivo pesa ~5 MB porque la canción va incrustada en base64, para que no dependa de internet ni de ningún archivo aparte. En la carpeta quedan dos respaldos que ya no hacen falta para que funcione: `cancion.m4a` (la canción actual, Río Roma) y `cancion.mp3` (la anterior, de Alejandro Sanz y Camila Cabello). Si quieres cambiar la canción, pásame el archivo o el link de YouTube y pídeme que la incruste.
