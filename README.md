# DETALLES
Antes de empezar a utilizar esto, tienes que tener varias cosas en cuenta e instaladas

- Tienes que tener Arch instalado en tu equipo
- Utilizar hyprland como escritorio (de eso va esta configuracion realmente)
- NVIDIA

Si tienes una grafica de NVIDIA es muy posible que te de problemas para mostrar la imagen, te recomiendo instalar steam (Si, la plataforma de videojuegos), trae consigo muchos drivers de compatibilidad de NVIDIA con linux, asi que si te da problemas puedes probar a instalarlo para que te de los drivers adecuados, sino, con la tarjeta integrada de intel no deberia de haber problemas como fue mi caso 

## Programas
- hyprlock

Este programa bloquea el equipo hasta que pongas la contraseña (Si no tienes el archivo de configuracion sera una pantalla en negro). En el archivo de configuracion ```hyprland.conf``` veras que esta asociado al atajo ```SUPER + L```. 

Para instalar hyprlock
```
sudo pacman -S hyprlock
``` 

-- Recuerda añadir al archivo de configuracion el atajo para poder activarlo o escribir en la terminal ```hyprlock``` --

- hypridle

Este programa sirve para ejecutar comandos cuando se esta un tiempo sin utilizar el ordenador, utilizado generalmente para que ponga la pantalla en negro cuando el ordenador lleva tiempo sin utilizarse.

Si quieres desactivarlo 
```
killall hypridle
```

Puedes reactivarlo con el comando ```hypridle```, pero tendras que mantener la terminal abierta

## Comandos Divertidos

- fastfetch

Este es el comando que te muestra los datos de tu equipo de una manera que parece hacker, te saldran por internet o te dira ChatGPT que el comando es neofetch, neofetch esta obsoleto y se retiro de los repositorios de Arch, fastfetch es la mejor alternativa

Para instalar:
```
sudo pacman -S fastfetch
```

Para ejecutar:

```
fastfetch
```

- figlet

Este comando te muestra texto de una forma divertida, es una tonteria pero es divertido

Para instalar:

```
sudo pacman -S figlet
```

Para utilizar:

```
figlet <Your text>
```

