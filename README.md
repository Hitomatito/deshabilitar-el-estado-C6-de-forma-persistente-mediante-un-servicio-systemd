# Solución para Congelamientos en Ubuntu con Procesadores AMD Ryzen (Deshabilitar Estado C6)

Este README proporciona una guía paso a paso para resolver problemas de congelamientos aleatorios en sistemas Ubuntu (específicamente probado en Ubuntu 24.04.3 LTS) en hardware AMD Ryzen de generaciones tempranas, como el Ryzen 5 PRO 2400GE en un Lenovo ThinkCentre M715q. El issue principal es causado por incompatibilidades en los estados de ahorro de energía (C-states, específicamente C6), que provocan freezes completos del sistema, especialmente en baja carga.

Esta solución utiliza la herramienta `zenstates.py` para deshabilitar el estado C6 de forma persistente mediante un servicio systemd. Es una solución definitiva y ampliamente probada en comunidades como Reddit, AskUbuntu y foros de AMD.

## Requisitos
- Ubuntu 20.04 o superior (probado en 24.04).
- Procesador AMD Ryzen (especialmente series 1000/2000 con APUs como Raven Ridge).
- Acceso root (usa `sudo`).
- Paquetes necesarios: `git`, `python3`, `msr-tools` (se instalan en los pasos).

**Nota:** Esta guía asume que estás en un entorno de terminal. Ejecuta los comandos uno por uno.

## Paso a Paso: Instalación y Configuración

### 1. Instalar Dependencias
Abre una terminal y ejecuta:
```
sudo apt update && sudo apt upgrade
sudo apt install git python3 msr-tools
```

Esto instala Git para clonar el repositorio, Python3 (ya incluido en Ubuntu) y herramientas MSR para acceder a registros del CPU.

### 2. Cargar el Módulo MSR (Persistente)
El módulo `msr` permite leer/escribir registros del procesador. Cárgalo temporalmente y hazlo persistente:
```
sudo modprobe msr
echo "msr" | sudo tee /etc/modules-load.d/msr.conf
```

### 3. Clonar el Repositorio de ZenStates-Linux
Clona la herramienta desde GitHub:
```
git clone https://github.com/r4m0n/ZenStates-Linux
cd ZenStates-Linux
```

Esto crea una carpeta `ZenStates-Linux` en tu directorio actual (generalmente `/home/tuusuario/ZenStates-Linux`).

### 4. Deshabilitar C6 Temporalmente (Prueba Inicial)
Ejecuta el script para deshabilitar C6:
```
sudo python3 zenstates.py --c6-disable
```

Deberías ver: `Disabling C6 state`. Esto aplica el cambio solo hasta el próximo reinicio.

### 5. Verificar el Cambio (Opcional pero Recomendado)
Usa `rdmsr` para confirmar el estado del registro MSR 0xC0010292:
```
sudo rdmsr -a 0xC0010292 | uniq
```

- Si C6 está **deshabilitado**: Muestra un valor como `52` (o `00000052`, sin el bit inicial alto).
- Si está **habilitado**: Muestra algo como `100000052`.

Prueba tu sistema brevemente. Si no hay freezes, procede a hacerlo persistente.

### 6. Hacer el Cambio Persistente con un Servicio Systemd
Para que se aplique automáticamente al inicio:
1. Crea el archivo de servicio:
   ```
   sudo nano /etc/systemd/system/disable-c6.service
   ```

2. Pega el siguiente contenido (reemplaza `/home/tuusuario` con tu ruta real, ej. `/home/james`):
   ```
   [Unit]
   Description=Disable Ryzen C6 state

   [Service]
   ExecStart=/usr/bin/python3 /home/tuusuario/ZenStates-Linux/zenstates.py --c6-disable

   [Install]
   WantedBy=multi-user.target
   ```

3. Guarda y sal del editor (en Nano: Ctrl+O, Enter, Ctrl+X).

4. Recarga systemd y habilita/inicia el servicio:
   ```
   sudo systemctl daemon-reload
   sudo systemctl enable disable-c6.service
   sudo systemctl start disable-c6.service
   ```

5. Verifica el status:
   ```
   sudo systemctl status disable-c6.service
   ```

   Debería mostrar "active (exited)" o "inactive (dead)" con status=0/SUCCESS, y un log como "Disabling C6 state".

### 7. Reiniciar y Verificar Persistencia
Reinicia tu PC:
```
sudo reboot
```

Después del reinicio, verifica de nuevo con:
```
sudo rdmsr -a 0xC0010292 | uniq
```

El valor debería indicar C6 deshabilitado. Usa el sistema durante 1-2 días para confirmar que los freezes han desaparecido.

## Solución de Problemas Comunes
- **Error "No such file or directory" al ejecutar `./zenstates.py`**: Usa `sudo python3 zenstates.py` en su lugar. El script no tiene permisos de ejecución directa por defecto.
- **Servicio falla al inicio**: Verifica logs con `journalctl -u disable-c6.service`. Corrige la ruta al script si es necesario y recarga con `sudo systemctl daemon-reload`.
- **Persisten los freezes**: 
  - Prueba en el BIOS: Entra al BIOS (F1/Delete), busca "Global C-state Control" o "Package C6 State" y deshabilítalo.
  - Alternativa vía kernel: Edita `/etc/default/grub`, agrega `processor.max_cstate=5` a `GRUB_CMDLINE_LINUX_DEFAULT`, luego `sudo update-grub` y reinicia.
  - Verifica hardware: Ejecuta `memtest86` para RAM o `sensors` para temperaturas.
- **Logs del sistema**: Usa `dmesg | grep -i error` o `journalctl -b -1 -p err` para clues sobre freezes.
