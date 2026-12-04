# Medicion Obra en Arch Linux

## Instalacion desde el release (recomendado)

1. Descarga el paquete desde la pagina de releases:
   `medicion-obra-<version>-1-x86_64.pkg.tar.zst`
2. Instalalo con pacman:

   ```bash
   sudo pacman -U medicion-obra-<version>-1-x86_64.pkg.tar.zst
   ```

3. Ejecuta `medicion-obra` desde una terminal o busca **Medicion Obra**
   en el menu de aplicaciones.

El paquete instala los mismos archivos que el `.deb` oficial:

- `/usr/bin/medicion-obra` (lanzador)
- `/usr/bin/medicion-obra-bin` (aplicacion PyInstaller)
- `/usr/share/applications/medicion-obra.desktop`
- `/usr/share/icons/hicolor/*/apps/medicion-obra.png`

Los datos del usuario se guardan en `~/.local/share/MedicionObra`.

## Compilar el paquete desde el PKGBUILD

```bash
cd packaging/arch
makepkg -si
```

Si no tienes el `.deb` junto al `PKGBUILD`, `makepkg` lo descarga
automaticamente del release indicado en `pkgver`.

## Actualizaciones

La aplicacion incluye autoactualizacion: al abrirla comprueba si hay una
version nueva en GitHub, la descarga y se reinicia sola. En Arch Linux la
extraccion del `.deb` se hace con `bsdtar` (libarchive), sin necesidad de
tener `dpkg` instalado. El binario actualizado se guarda en
`~/.local/share/MedicionObra/medicion-obra-bin` y el lanzador lo usa
preferentemente sobre el binario del sistema.

Para actualizar el paquete del sistema con pacman, descarga el nuevo
`.pkg.tar.zst` del release y ejecuta `sudo pacman -U ...` de nuevo.
