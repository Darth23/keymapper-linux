# Configuración en CachyOS Linux y Waydroid

Esta guía prepara los permisos del sistema anfitrión sin ejecutar `x360-keymapper` como `root` y habilita la detección *hotplug* dentro de Waydroid.

## 1. Habilitar el módulo `uinput`

```bash
sudo modprobe uinput
echo "uinput" | sudo tee /etc/modules-load.d/uinput.conf
```

## 2. Permisos para `/dev/input` y `/dev/uinput`

Añade tu usuario al grupo `input` (necesario para leer el teclado físico en `/dev/input/event*`):

```bash
sudo usermod -aG input "$USER"
```

Instala la regla `udev` incluida en el repositorio:

```bash
sudo cp contrib/99-uinput-gamepad.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

> **Importante:** Cierra tu sesión de Wayland y vuelve a iniciar sesión para que los cambios de grupo surtan efecto.

Comprueba los permisos tras volver a entrar:

```bash
groups                  # Debe incluir "input"
ls -l /dev/uinput       # Debe mostrar crw-rw----+ y grupo input
```

## 3. Habilitar paso de mandos en Waydroid

Waydroid bloquea por defecto los eventos `udev`/`uevent` del host dentro del contenedor Android. Actívalos con:

```bash
waydroid prop set persist.waydroid.udev true
waydroid prop set persist.waydroid.uevent true
waydroid session stop
```

## 4. Secuencia de arranque recomendada

Android reconoce el mando de forma fiable cuando el dispositivo virtual se crea **después** de que la sesión de Waydroid esté iniciada:

1. Abre Waydroid (`waydroid show-full-ui`).
2. Espera a ver el lanzador de Android.
3. En una terminal del host, inicia el mapeador:
   ```bash
   x360-keymapper --profile profiles/7ds_origin.toml
   ```
4. Inicia *The Seven Deadly Sins: Origin* y pulsa cualquier tecla mapeada (`Space` o `WASD`) para activar el modo mando.