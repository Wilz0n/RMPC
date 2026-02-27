# Configuracion DEV
> En este caso la configuracion DEV sera para hacer pruebas dentro del theme oh funciones extras agregadas dentro de rmpc

# Pasos de configuracion para el RMPC y MPD:

### LINK documentacion:

> Pagina para documentacion: [RMPC](https://rmpc.mierak.dev/installation/#installation-methods)

# Instalacion:

### Instalacion de MPD:

```bash
sudo pacman -S mpd
```

### Configuracion de MPD:

> Crea la carpeta de configuración si no existe: mkdir -p ~/.config/mpd. Debes crear un archivo ~/.config/mpd/mpd.conf indicando dónde está tu carpeta de música.


### Ejecutar servidor de MPD:

```bash
systemctl --user enable --now mpd

```

## Instalacion de RMPC:

```bash
yay -S rmpc-git

```

## Instala Ueberzug++:

```bash
yay -S ueberzugpp

```

### Configuracion de MPD:

> configurar en: "~/.config/mpd/mpd.conf" Solo usar esta configuracion si se usa Pipewire o PulseAudio:


```bash
audio_output {
        type            "pulse"
        name            "pulse audio"
        mixer_type      "software"    # <--- ESTA ES LA LÍNEA CLAVE
}
```
### Luego reiniciar app:

systemctl --user restart mpd

### Configuracion y arreglo de iconos oh themes:

> Crear carpeta de themes:

```bash
mkdir -p ~/.config/rmpc/themes

```
> Crear archivo personazliado como por ejemplo "mi-estilo.ron" por ultimo colocar lo siguiente dentro del archivo creado "mi-estilo.ron":

### Ejemplo de datos

```bash
#![enable(implicit_some)]
(
    // Colores base (puedes cambiarlos luego)
    album_art_placeholder: Some(" "),
    
    // ESTA ES LA PARTE QUE SOLUCIONA LOS ICONOS
    symbols: (
        song: " ",       // Icono de nota musical
        dir: " ",        // Icono de carpeta
        marker: "󰄾 ",     // Indicador de canción seleccionada
        ellipsis: "…",
        v_line: "│",
        h_line: "─",
    ),

    // Bordes redondeados como en tu imagen
    border_symbols: (
        top_left: "╭",
        top_right: "╮",
        bottom_left: "╰",
        bottom_right: "╯",
        horizontal: "─",
        vertical: "│",
    ),
)

```

## Ultima configuracion de themes:

### Conectar themes con rmpc:
>Realizar la conexion con rmpc y el theme en este apartado se configura el fragmento de codigo llamado "theme" y se coloca el estilo previamente creaco por ejemplo "mi-estilo" pero no colocar el ".ron"

```bash
~/.config/rmpc/config.ron
```

## Datos Importantes:

>Mencionar que en este caso para poder escuchar la musica sin problemas es preferible tenerlo dentro de la misma carpeta de "Musica" ya que es la carpeta predeterminada dond ebuscara la musica el "rmpc"
