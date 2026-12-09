# Danx Chess

Ajedrez para teléfono: contra la máquina, dos jugadores y en línea con código de sala.

## 1. Publicarlo (GitHub Pages)
1. En GitHub crea un repositorio, por ejemplo `danx-chess`.
2. Toca **Add file → Upload files** y sube: `index.html`, `config.js`, `hombre.mp4`, `mujer.mp4`, `README.md`.
3. Ve a **Settings → Pages**, en *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. En unos minutos tendrás el enlace del juego en esa misma pantalla.

## 2. Activar el juego en línea (Supabase)
1. Entra a https://supabase.com y crea un proyecto.
2. Abre el botón **Connect** y copia la **Project URL** y la clave **publishable**.
3. En GitHub abre `config.js`, toca el lápiz, pega los dos datos y guarda.
4. No hay que crear tablas. En los ajustes de Realtime, "Allow public access to channels" debe estar activado (viene así).

Para jugar: uno toca **Online → Crear sala** y le pasa el código al otro, que toca **Unirme**.

## Cosas que debes saber
- Las salas son canales públicos: sirven para jugar con amigos. Antes de abrirlo a desconocidos faltan cuentas,
  canales privados, moderación en servidor y reportes que te lleguen.
- La edad la escribe cada jugador y no se verifica.
- El filtro de palabras corre en el teléfono.
- `hombre.mp4` y `mujer.mp4` parecen escenas con derechos de autor. Publicarlas puede hacer que GitHub retire
  la página. Reemplázalas por videos propios usando los mismos nombres.
