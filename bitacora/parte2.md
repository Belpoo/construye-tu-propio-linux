# Bitácora - Parte 2: proyecto construir SO

- **Estudiante:** Rossibel Daniela Ibarra Díaz - 240420241052
- **Asignatura:** Sistemas Operativos

$\color{#9babbe}\text{───────────────────────────────────────────────────}$

### Parte 2: Espacio de usuario y dispositivos

#### E1: BusyBox compilado (P1, P2)

<aside>
<img src="https://app.notion.com/icons/checkmark_lightgray.svg" alt="https://app.notion.com/icons/checkmark_lightgray.svg" width="40px" />

![image.png](image.png)

![image.png](image%201.png)

**P1: ¿Cuánto pesa busybox y cuántos enlaces creó? Compara con el init de la Parte 1.**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

BusyBox pesa 2.3 MB y creó 402 enlaces simbólicos. Comparado con el `init` de la Parte 1 que pesaba 742 KB, BusyBox pesa más, pero tiene sentido porque ese solo archivo mete adentro 402 comandos. Con un solo ejecutable ya se tiene un sistema donde se pueden hacer cosas

</aside>

---

**P2: ¿A dónde apunta rootfs/bin/ls? ¿Cómo un solo programa se comporta como ls, cp y mount?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

`rootfs/bin/ls` apunta a `busybox`. Lo que pasa es que cuando uno ejecuta `ls`, en realidad lo que corre es BusyBox, pero BusyBox revisa cómo lo llamaron (eso es `argv[0]`). Si lo llamaron como `ls`, lista archivos. Si lo llamaron como `mount`, monta. Mismo programa, pero se comporta diferente según el nombre con el que lo ejecuten

</aside>

</aside>

#### E2: Script /init comentado (P3, P4)

<aside>
<img src="https://app.notion.com/icons/checkmark_lightgray.svg" alt="https://app.notion.com/icons/checkmark_lightgray.svg" width="40px" />

**P3: ¿Para qué sirve cada carpeta?**

| Carpeta | Para qué sirve | ¿Vacía al empaquetar? |
| --- | --- | --- |
| `dev` | Archivos de dispositivo (consola, disco, etc.) | Solo tiene `console` , `devtmpfs` la llena al arrancar |
| `proc` | Información de procesos y del sistema | Sí, se llena cuando se monta `proc` |
| `sys` | Modelo de dispositivos del kernel | Sí, se llena cuando se monta `sysfs` |
| `etc` | Archivos de configuración del sistema | Vacía por ahora |
| `tmp` | Archivos temporales | Vacía |
| `root` | Carpeta del usuario root | Vacía |

**P4: ¿Por qué el script usa `exec`? ¿Qué PID tendrá la terminal?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

`exec` reemplaza el proceso actual por otro sin crear uno nuevo. Como el script arrancó siendo PID 1 (porque el kernel lo ejecutó como `/init`), cuando llega a `exec setsid cttyhack sh`, el shell `sh` toma el lugar del script y se queda con el mismo PID. Entonces la terminal debería tener PID 1

</aside>

</aside>

#### E3: Arranque y terminal (P5, P6, P7)

<aside>
<img src="https://app.notion.com/icons/checkmark_lightgray.svg" alt="https://app.notion.com/icons/checkmark_lightgray.svg" width="40px" />

![image.png](a87cf53f-1ae4-491e-88b2-937681c132d4.png)

![image.png](7fa72985-a20e-451f-83fe-f6b5257d0672.png)

![image.png](image%202.png)

**P5: ¿Qué PID muestra `echo $$`? ¿Qué procesos hay?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Da PID 1, o sea que sí coincide con lo que se predijo en P4. En `ps` salen: `sh` con PID 1 (la terminal) y `ps` con PID 62 (el comando que se acaba de ejecutar). Los que salen entre corchetes como `[kthreadd]` o `[kworker/...]` son procesos internos del kernel que él crea solo para hacer mantenimiento, no son programas de usuario.

</aside>

**P6: ¿Qué mensaje apareció al escribir `exit`?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

`Kernel panic - not syncing: Attempted to kill init!` → es el mismo panic de la Actividad 5 de la Parte 1. El shell era PID 1, y al escribir `exit` terminó. El kernel no puede continuar sin PID 1, necesita que esté vivo siempre

</aside>

**P7: Salida de `mount`**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

El script montó 3 sistemas de archivos:

- `proc on /proc` → info de procesos y del sistema
- `sysfs on /sys` → los dispositivos que tiene el kernel
- `devtmpfs on /dev` → archivos de dispositivo que el kernel crea automáticamente
- También aparece `rootfs on /` que es el initramfs ya descomprimido en la RAM.
</aside>

</aside>

#### E4: /proc, /sys y dispositivos (P8–P15)

<aside>
<img src="https://app.notion.com/icons/checkmark_lightgray.svg" alt="https://app.notion.com/icons/checkmark_lightgray.svg" width="40px" />

![image.png](image%203.png)

![image.png](image%204.png)

**P8. ¿Qué mostró `ps` después de `umount /proc`? Explique de dónde obtiene `ps` la información.**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Después de `umount /proc`, `ps` no mostró ningún proceso. Como `ps` saca su información leyendo `/proc`, sin `/proc` montado, no hay de dónde leer

</aside>

---

![image.png](94da94a9-e4c1-425b-a095-485336997079.png)

![image.png](image%205.png)

![image.png](image%206.png)

![image.png](image%207.png)

![image.png](image%208.png)

**P9. En `/proc/1/status`, identifique Name, State, PPid y VmRSS. ¿Qué programa es PID 1 y cuánta memoria física usa?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Name = `sh`, State = `R (running)`, PPid = `0`, Pid = `1`. O sea que el PID 1 es el shell `sh` de BusyBox, el que se usa como terminal

</aside>

**P10. `ls -l /proc/meminfo` muestra tamaño 0, pero `cat` muestra contenido. Explique por qué.**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Como `/proc/meminfo` no es un archivo real guardado en disco. El kernel lo genera cuando alguien lo lee. Antes de eso no hay contenido y por eso `ls` marca tamaño 0

</aside>

**P11. Compare MemTotal con los 256 MB que se le dieron a QEMU. ¿Por qué no son iguales?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

MemTotal dice 220344 kB, que son como 215 MB. No llega a 256 MB porque el kernel agarra parte de la RAM para él (su código, sus tablas internas…). Lo que queda después de eso es lo que se reporta

</aside>

---

![image.png](image%209.png)

**P12. ¿Qué interfaces de red y dispositivos de bloque aparecen en `/sys`? ¿Quién los creó?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

En `/sys/class/net` aparecen `eth0`, `lo` y `sit0` (interfaces de red). En `/sys/block` aparecen `loop0` a `loop7` y `sr0` (dispositivos de bloque), los creó el kernel solo al detectar los dispositivos virtuales de QEMU.

</aside>

---

![image.png](image%2010.png)

![image.png](3ecd20b5-d20f-4db2-ba23-704a383ab0d1.png)

![image.png](image%2011.png)

![image.png](image%2012.png)

![image.png](image%2013.png)

**P13. ¿Cuántos archivos había en `/dev` con devtmpfs y cuántos quedaron al desmontarlo? ¿De dónde salió el que quedó?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Con devtmpfs había 111 archivos en `/dev`. Al desmontarlo quedó solo 1 → `console`. Ese `console` no lo creó devtmpfs, se creó a mano con `mknod` cuando se armó el initramfs. Al desmontar devtmpfs se borran todos los que el kernel había puesto y solo queda lo del initramfs original

</aside>

**P14. `/dev/mi_consola` no se llama `console`, pero el texto apareció en pantalla. Explique qué identifica realmente a un dispositivo.**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Porque lo que identifica a un dispositivo no es el nombre sino los números mayor y menor. `console` tiene 5,1 y `mi_consola` también tiene 5,1 (porque se creó con `mknod /dev/mi_consola c 5 1`), al tener los mismos números, el kernel los manda al mismo controlador. El nombre es solo una etiqueta para nosotros.

</aside>

**P15. Compare crear dispositivos con `mknod` y usar devtmpfs. ¿Qué problema habría con cientos de dispositivos creados a mano?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Con `mknod` toca saber de cada dispositivo el tipo, el número, y crearlo uno por uno. Con devtmpfs el kernel detecta todo y crea los archivos solo. Si se tuvieran cientos de dispositivos, hacerlo a mano sería muy tedioso y fácil de equivocarse. Y si se conecta algo nuevo como una USB, tocaría crear el archivo a mano. Con devtmpfs eso pasa automáticamente

</aside>

</aside>

#### E5: Interrupciones y E/S (P16–P18)

<aside>
<img src="https://app.notion.com/icons/checkmark_lightgray.svg" alt="https://app.notion.com/icons/checkmark_lightgray.svg" width="40px" />

![image.png](image%2014.png)

**P16. ¿Cuánto aumentó el contador de ttyS0 al presionar teclas? ¿En qué línea IRQ está? ¿Qué hace el kernel en cada interrupción?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Antes tenía 1998 interrupciones, después 2242. Subió 244. Está en IRQ 4. Lo que pasa es que cada tecla que se presiona genera una interrupción porque el puerto serie le avisa al procesador "llegó un dato", el kernel para lo que estaba haciendo, lee ese dato y sigue.

</aside>

---

![image.png](image%2015.png)

**P17. ¿Qué velocidad reportó el primer `dd`? ¿Por qué es tan alta si no hay disco?**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Reportó **6.1 GB/s**. Es tan rápido porque `/dev/zero` y `/dev/null` son dispositivos virtuales, no tocan disco. Leer de `/dev/zero` genera ceros en memoria y escribir en `/dev/null` los bota. Todo pasa en RAM y CPU, por eso la velocidad es tan alta.

</aside>

**P18. `/tmp` no tiene disco detrás. ¿Dónde se guardaron los 20 MB del segundo `dd`? Use MemFree para justificarlo.**

<aside>
<img src="https://app.notion.com/icons/chat_lightgray.svg" alt="https://app.notion.com/icons/chat_lightgray.svg" width="40px" />

Se guardaron en la RAM, `/tmp` no tiene disco. Se nota porque MemFree antes marcaba 206112 kB y después bajó a 185532 kB, o sea unos 20 MB menos, que es justo lo que se escribió con `dd`.

</aside>

</aside>

#### Trabajo autónomo

<aside>
<img src="https://app.notion.com/icons/checkmark_lightgray.svg" alt="https://app.notion.com/icons/checkmark_lightgray.svg" width="40px" />

![image.png](image%2016.png)

| Carpeta | Para qué sirve |
| --- | --- |
| `bin/` | Comandos de usuario (ls, cp, sh). Son enlaces simbólicos a busybox |
| `sbin/` | Comandos de administración (mount, poweroff, reboot) |
| `usr/bin/` y `usr/sbin/` | Más comandos, misma lógica que bin y sbin |
| `dev/` | Archivos de dispositivo. Solo tiene `console` en el paquete; `devtmpfs` la llena al arrancar |
| `proc/` | Vacía en el paquete. Al montar `proc`, el kernel la llena con info de procesos y del sistema |
| `sys/` | Vacía en el paquete. Al montar `sysfs`, el kernel la llena con el modelo de dispositivos |
| `etc/` | Configuración del sistema. Vacía por ahora |
| `tmp/` | Archivos temporales. Vive en RAM |
| `root/` | Carpeta personal del usuario root. Vacía |

**Tabla de montajes del script /init**

| Sistema de archivos | Comando en /init | Montado en | Qué información expone | Qué falla sin él |
| --- | --- | --- | --- | --- |
| proc | `mount -t proc proc /proc` | `/proc` | Procesos, memoria, CPU, uptime | `ps` no muestra nada |
| sysfs | `mount -t sysfs sysfs /sys` | `/sys` | Dispositivos, buses, controladores | No se puede ver qué hardware hay |
| devtmpfs | `mount -t devtmpfs devtmpfs /dev` | `/dev` | Un archivo por cada dispositivo detectado | No se puede acceder a dispositivos |

**Script /init comentado**

```
#!/bin/sh                                 # Le dice al kernel que ejecute este archivo con el shell sh
export PATH=/sbin:/usr/sbin:/bin:/usr/bin  # Define dónde buscar los comandos
mount -t proc proc /proc                  # Hace visible la info de procesos y sistema
mount -t sysfs sysfs /sys                 # Hace visible el modelo de dispositivos
mount -t devtmpfs devtmpfs /dev           # Llena /dev con los dispositivos que el kernel detectó
hostname milinux-rossibel                  # Le da nombre al sistema
echo                                      # Línea vacía
echo "=== Mi Linux Rossibel... ==="       # Muestra el encabezado
echo "Kernel: $(uname -r)  Procesos: ..." # Muestra versión del kernel y cantidad de procesos
echo                                      # Línea vacía
exec setsid cttyhack sh                   # Reemplaza este script por una terminal; hereda PID 1
```

</aside>