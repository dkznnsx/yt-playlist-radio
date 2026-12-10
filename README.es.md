<p align="center">
  <img src="plugins/gta6-custom-radio/yt-playlist-radio.jpeg" alt="Logotipo de YT Playlist Radio" width="180">
</p>

# YT Playlist Radio

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

Escucha tus listas de YouTube o YouTube Music en una emisora personalizada del modo historia de GTA VI. Una vez configurada, la radio funciona con el navegador cerrado.

[Descarga el ZIP de la última versión](https://github.com/dkznnsx/yt-playlist-radio/releases/latest)

![YT Playlist Radio seleccionada en la rueda de radio de GTA VI en una versión de prueba](docs/images/radio-wheel.png)

## Instalación

1. Usa un port de Windows compatible con VISE y con la versión **1.0.2.1** de GTA VI. Instala [VISE](https://github.com/letilav0/VISE/releases) en el port si hace falta. Probado con Larp 1.2.1 y VISE 0.3.2.
2. Cierra el juego y extrae el ZIP. Copia la carpeta `plugins` junto al ejecutable del port. En Larp, cópiala en `Larp/bin/`, junto a `larp.exe`. Si ya usas GTA6 Custom Radio, haz una copia del plugin y de su configuración antes de combinar las carpetas.
3. Abre `plugins/gta6-custom-radio/youtube.txt` en esa misma carpeta. En YouTube o YouTube Music, abre la **página de la lista de reproducción** y copia la dirección completa. Usa el enlace con **`/playlist?list=`**. Al abrir una canción de la lista, YouTube suele mostrar un enlace **`/watch?v=`** que corresponde al vídeo individual.
4. Añade una línea por lista con el formato `Nombre=URL`. El nombre aparece en el panel de la radio. Sustituye el nombre y el enlace completo por los de tu lista. La emisora se activa cuando añades un enlace de lista.

```text
Viaje Nocturno=https://www.youtube.com/playlist?list=TU_ID_DE_LISTA
```

5. Abre el modo historia, entra en un vehículo y selecciona **YT Playlist Radio**. En el primer inicio con una lista, el mod descarga las herramientas de reproducción. Usa una lista pública u oculta que se pueda abrir sin iniciar sesión. La radio omite los vídeos que YouTube marque como privados o no disponibles.

## Controles

| Botón | Acción |
| --- | --- |
| RT + B | Siguiente pista |
| RT + X | Pista anterior |
| Y | Subir el volumen en la rueda de radio |
| B | Bajar el volumen en la rueda de radio |
| LT | Cambiar de lista en la rueda de radio cuando haya dos enlaces o más |

**Random Mix** mezcla al azar las pistas de todas las listas configuradas y elimina los duplicados. La lista seleccionada sigue reproduciéndose en silencio al cambiar de emisora. Al volver, escucharás la canción que esté en curso.

## Créditos

Basado en [GTA6 Custom Radio de kunaiss](https://github.com/kunaiss/GTA-6-Custom-Radio-Station), una adaptación de [GTA6-FM de mastersword64](https://github.com/mastersword64/GTA6-FM). Desarrollado con el [SDK de VISE](https://github.com/letilav0/VISE).
