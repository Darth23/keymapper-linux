# Compilación e instalación

Esta guía detalla las distintas formas de compilar e instalar `x360-keymapper` en **CachyOS** y distribuciones basadas en **Arch Linux**.

## 1. Dependencias de compilación

`x360-keymapper` no requiere librerías externas en C fuera de `glibc` y las cabeceras estándar del sistema. Solo necesitas:

```bash
sudo pacman -S --needed base-devel git rust
```

Opcional (recomendado para pruebas):

```bash
sudo pacman -S --needed evtest
```

> **Nota sobre `rust` vs `rustup`:** en Arch/CachyOS no instales ambos a la vez. Si usas `rustup`, ejecuta `rustup default stable` antes de compilar.

---

## 2. Métodos de compilación e instalación

### Método A: Compilación local + instalación en `/usr/local/bin`

Ideal si quieres compilar desde el código fuente y que el binario esté disponible para todo el sistema sin depender de `~/.cargo/bin`:

```bash
git clone https://github.com/Darth23/x360-keymapper.git
cd x360-keymapper

# Compilar binario optimizado (release)
cargo build --release --locked

# Instalar binario y perfil por defecto
sudo install -Dm755 target/release/x360-keymapper /usr/local/bin/x360-keymapper
mkdir -p ~/.config/x360-keymapper
install -Dm644 profiles/7ds_origin.toml ~/.config/x360-keymapper/7ds_origin.toml
```

Ejecución:

```bash
x360-keymapper --profile ~/.config/x360-keymapper/7ds_origin.toml
```

### Método B: Instalación directa con Cargo

Instala el ejecutable en `~/.cargo/bin/x360-keymapper`:

```bash
# Desde una copia local clonada
cargo install --path . --locked

# O directamente desde GitHub sin clonar manualmente
cargo install --git https://github.com/<tu-usuario>/x360-keymapper.git --locked
```

Si tu shell no encuentra el comando `x360-keymapper`, añade `~/.cargo/bin` a tu `PATH`:

- **Fish (por defecto en CachyOS):**
  ```fish
  fish_add_path ~/.cargo/bin
  ```
- **Bash / Zsh:**
  ```bash
  export PATH="$HOME/.cargo/bin:$PATH"
  ```

### Método C: Paquete nativo con `makepkg` (recomendado en CachyOS/Arch)

Permite gestionar la instalación y desinstalación directamente con `pacman`, además de instalar automáticamente la carga del módulo `uinput` y la regla `udev`:

```bash
git clone https://github.com/<tu-usuario>/x360-keymapper.git
cd x360-keymapper/contrib
makepkg -si
```

Luego copia el perfil a tu carpeta de usuario para editarlo sin `sudo`:

```bash
mkdir -p ~/.config/x360-keymapper
cp /usr/share/x360-keymapper/profiles/7ds_origin.toml ~/.config/x360-keymapper/
```

*(Recuerda añadir tu usuario al grupo `input` y reiniciar sesión como se indica en [setup-cachyos-waydroid.md](setup-cachyos-waydroid.md)).*

---

## 3. Verificación rápida de la instalación

```bash
x360-keymapper --help
x360-keymapper --list
```

---

## 4. Actualización y desinstalación

### Si instalaste con `makepkg`
```bash
# Actualizar tras hacer git pull
cd x360-keymapper/contrib
makepkg -si

# Desinstalar
sudo pacman -Rns x360-keymapper
```

### Si instalaste con `cargo install`
```bash
cargo uninstall x360-keymapper
```

### Si instalaste manualmente en `/usr/local/bin`
```bash
sudo rm -f /usr/local/bin/x360-keymapper
rm -rf ~/.config/x360-keymapper
```