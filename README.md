# 🎵 Blue's — Musicoterapia digital

> Plataforma web que acompaña tu bienestar emocional con música. Elige cómo te sientes y escucha una playlist pensada para ese momento.

🥈 **2.º lugar en CREA-J 2026** · Desarrollo de Software, 1°C · Colegio Don Bosco

🔗 **Demo:** [enlace a GitHub Pages]

![Captura de Blue's](docs/captura-home.png)

<img width="1904" height="783" alt="image" src="https://github.com/user-attachments/assets/8127c663-fbbc-4c9e-a768-917f49d6bbe6" />

<img width="684" height="816" alt="image" src="https://github.com/user-attachments/assets/4f1b7da5-0141-4ac8-9dc3-fa10f42d7ff9" />

<img width="885" height="804" alt="image" src="https://github.com/user-attachments/assets/5ec7d6ff-0f2f-4af3-bded-11d27a505832" />

## ¿Qué es Blue's?

Blue's nació para acercar la musicoterapia a más personas de forma sencilla y accesible. La música no sustituye a un profesional, pero puede ser una herramienta de apoyo para relajarse, expresar emociones y encontrar calma.

## Funcionalidades

- **5 playlists por emoción:** Tranquilo, Alegre, Ansioso, Triste y Amor, con reproductor de Spotify integrado.
- **Sección "La ciencia detrás de esta playlist":** explica con investigación (PubMed) por qué se eligió cada selección.
- **Búsqueda, favoritos y reproducción aleatoria** dentro de cada playlist.
- **Botón "Sorpréndeme":** elige una playlist al azar.
- **Minijuego "Adivina la Emoción":** 30 segundos por ronda, 3 aciertos para ganar y 3 fallos para perder, con confeti y sonido.
- **Sección de Blues:** historia del género y cinco canciones esenciales.
- **Registro e inicio de sesión** con validación de formularios.
- **Modo claro/oscuro** y **cambio de idioma** (español/inglés).
- **Diseño responsive**, carrusel de imágenes y fondos animados con canvas.
- **Formulario de contacto** con panel interno para el equipo.

## Tecnologías

HTML5 · CSS3 · JavaScript (vanilla) · Canvas API · Web Storage (localStorage/sessionStorage) · Spotify Embed

No usa frameworks ni librerías externas.

## Estructura

```
├── html/     # Páginas (start, home, playlists, juego, login, registro, blues)
├── css/      # Estilos por sección, modo claro y responsive
├── js/       # Lógica: playlists, juego, sesión, idioma, tema, fondos
├── images/
└── sounds/
```

## Cómo ejecutarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/alem3jia774-byte/[nombre-del-repo].git
   ```
2. Abre `html/start.html` en el navegador, o usa la extensión Live Server de VS Code.
3. Regístrate o crea una cuenta para acceder al contenido.

## Decisiones técnicas

- **Playlists dirigidas por HTML:** cada canción se define con atributos `data-*` y un único `playlist.js` genera la lista, el buscador y los favoritos para las cinco playlists.
- **Control de acceso en el cliente:** las páginas protegidas comprueban la sesión y redirigen si no hay usuario.
- **Honestidad científica:** en la playlist de ansiedad aclaramos que 432 Hz es una característica de la selección y no una tecnología demostrada.

## ⚠️ Nota sobre la autenticación

El registro y el inicio de sesión son una **simulación con fines académicos**: los datos se guardan en `localStorage` del navegador, sin servidor ni cifrado. **No uses contraseñas reales.** Una versión de producción necesitaría un backend con contraseñas hasheadas.

## Equipo

- Iker Mejía
- Enrique Ramos
- Samantha Rivas
- Fernanda Romualdo

**Asesor:** Ing. Carlos Amílcar Chávez

## Aviso

Sitio con fines estrictamente académicos y educativos, sin fines de lucro. El material audiovisual pertenece a sus respectivos autores bajo el derecho de cita didáctica.
