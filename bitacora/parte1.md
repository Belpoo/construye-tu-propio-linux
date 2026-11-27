# Bitácora - Parte 1: proyecto construir SO

- **Estudiante:** Rossibel Daniela Ibarra Díaz - 240420241052
- **Asignatura:** Sistemas Operativos

$\color{#9babbe}\text{───────────────────────────────────────────────────}$

### **Parte 1:** Kernel y arranque mínimo

#### Evidencia E1: captura de file + tiempo de compilación + recursos VM

![image.png](image.png)

![image.png](image%201.png)

- **Tiempo de compilación:** 11m 45s
- **CPUs de la VM:** 4
- **RAM de la VM:** 6 GB

---

#### **Respuestas P1 a P5 (Actividad 1)**

- P1. En General setup → Local version, ¿qué valor aparece? ¿Dónde lo viste antes?
    
    <aside>
    
    El valor es `-rossibel` (con el guion), lo vi en la salida de `file` cuando verifiqué el kernel, decía `version 6.18.53-rossibel`. Es el sufijo que configuré con `scripts/config --set-str LOCALVERSION`
    
    </aside>
    
- P2. En Processor type and features, ¿cuál es el número máximo de CPU que soporta este kernel?
    
    <aside>
    
    Dice que el kernel soporta como máximo **64 CPUs**. Mi maquina virtual tiene 4 entonces sobra. Ese número indica que este kernel puede ejecutarse en una máquina con hasta 64 procesadores
    
    </aside>
    
- P3. En File systems, ¿ext4 está marcado con `[*]` o con `<M>`? Explique qué cambiaría si fuera módulo y el disco raíz usara ext4.
    
    <aside>
    
    Está como `<*>` (built-in, dentro del kernel). Si fuera módulo `<M>` el código de ext4 estaría en un archivo aparte que se carga después. Pero si el disco raíz usa ext4, el kernel necesita poder leerlo para arrancar. Si ese código está en un archivo *dentro* de ese mismo disco que todavía no puede leer, se queda trabado. Por eso ext4 tiene que ir dentro del kernel cuando el disco raíz lo usa.
    
    </aside>
    
- P4. Busque con `/` las opciones BLK_DEV_INITRD y SERIAL_8250_CONSOLE. ¿En qué menú están y qué valor tienen? ¿Para qué las necesitará el proyecto?
    
    <aside>
    
    **BLK_DEV_INITRD:**
    
    - **Menú:** está en General setup → Initial RAM filesystem and RAM disk support
    - **Valor:** `y` (osea activado)
    - **Para qué se necesita?** porque es la opción que le permite al kernel cargar un initramfs. Si está apagada, el kernel ignora el initramfs que le paso con `-initrd` y no encuentra el programa `/init`.
    
    **SERIAL_8250_CONSOLE:**
    
    - **Menú:** está en Device Drivers → Character devices → Enable TTY → Serial drivers → 8250/16550 → Console on 8250/16550
    - **Valor:** `y` (está activado)
    - **Para qué se necesita?** porque cuando arranco QEMU con `-nographic` y `console=ttyS0`, los mensajes del kernel llegan a la terminal por el puerto serie. Sin esta opción no vería nada.
    </aside>
    
- P5. Cuente cuántas opciones quedaron dentro del kernel y cuántas como módulo.
    
    <aside>
    
    1627 con `=y` (dentro del kernel), 12 con `=m` (como módulo). En total 1639 funciones activas. Todo lo demás está apagado (`is not set`), porque ese código no existe en mi kernel.
    
    ![image.png](image%202.png)
    
    </aside>
    

![image.png](image%203.png)

---

#### **Respuestas P6 a P8 (Actividad 3)**

![image.png](image%204.png)

- P6. Copie la línea `Linux version ...`, la línea `Command line: ...` y la línea `Memory: ...`. Explique qué informa cada una.
    
    <aside>
    
    ![image.png](image%205.png)
    
    `Linux version 6.18.53-rossibel (rossibel@debian) (gcc ...)` → Muestra qué versión del kernel está corriendo, en qué máquina se compiló y con qué compilador.
    
    `Command line: console=ttyS0` → Son los parámetros que QEMU (haciendo el papel de cargador de arranque) le pasó al kernel. En este caso solo uno: que use el puerto serie como consola.
    
    `Memory: 213060K/261624K available (18847K kernel code, 2905K rwd)` → Dice cuánta RAM tiene la máquina y cuánta queda disponible. Se le dieron 256 MB a QEMU. De ahí el kernel usa una parte para cargarse a sí mismo (su código, tablas internas), y lo que sobra es lo que reporta como disponible.
    
    </aside>
    
- P7. El kernel arrancó y reconoció el hardware. Entonces, ¿por qué se detiene? Explique qué estaba buscando y no encontró.
    
    <aside>
    
    El kernel sí arrancó bien: detectó la CPU, la memoria, los dispositivos. Pero necesitaba un lugar donde buscar programas para ejecutar (un disco o un initramfs) y como no le pasé ni disco ni initramfs, no encontró nada. El error fue `Unable to mount root fs on unknown-block(0,0)` que dice esto: “no hay dispositivo de almacenamiento”
    
    </aside>
    
- P8. ¿Un kernel solo, sin ningún programa de usuario, es un sistema operativo usable? Justifique con lo observado.
    
    <aside>
    
    No lo es. Aunque el kernel arrancó, funcionó y detectó el hardware, no pudo hacer nada que fuera útil. Se quedó esperando un programa que nunca llegó y se detuvo con un kernel panic.
    
    Un kernel solo administra el hardware pero para poder funcionar necesita al menos un programa (PID 1) para que alguien pueda usar el sistema. Entonces cuando no hay programas da panic.
    
    </aside>
    

---

#### **Respuestas P9 a P12 (Actividad 4)**

![image.png](image%206.png)

- P9. ¿Qué PID y PPID tiene su programa? ¿Por qué el PPID es 0, si en Linux todo proceso tiene un padre?
    
    <aside>
    
    - **PID: 1** → primer proceso del sistema
    - **PPID: 0** → En Linux, todo proceso lo crea otro proceso, y el padre se identifica con PPID. PID 1 es la excepción porque lo creó el kernel directamente, y el kernel no es un proceso. Entonces por eso PPID es 0
    </aside>
    
- P10. ¿Por qué el programa se compiló con `-static`? Prediga qué pasaría sin esa opción (lo comprobarán en la Parte 3).
    
    <aside>
    
    El initramfs solo tiene mi programa y `dev/console` nada más. No tiene bibliotecas como `libc.so`. Si compilo sin esa opción, al arrancar el programa buscaría esas bibliotecas y no las encontraría. Con `-static`, gcc copia el código de las bibliotecas dentro del ejecutable y por eso pesa 742 KB, pero funciona solo sin depender de nada.
    
    </aside>
    
- P11. En el arranque de 4.5, ¿qué parámetros llegaron como `argv`, cuáles como variables de entorno y cuáles no llegaron? Busque en el log la línea `Unknown kernel command line parameters` y explique la regla que usa el kernel.
    
    <aside>
    
    El kernel usa los que reconoce. Los que no reconoce: si tienen `=` van como variable de entorno, si no tienen `=` van como argumento
    
    | Parámetro | ¿Dónde llegó? | ¿Por qué? |
    | --- | --- | --- |
    | `console=ttyS0` | No llegó al programa | El kernel lo reconoce y lo usa él mismo |
    | `quiet` | No llegó al programa | El kernel lo reconoce y lo usa él mismo (reduce mensajes) |
    | `hola` | `argv[1]` | El kernel no lo reconoce, no tiene `=`, así que lo pasa como argumento |
    | `EQUIPO=03` | Variable de entorno | El kernel no lo reconoce, tiene `=`, así que lo pasa como variable de entorno |
    </aside>
    
- P12. Compare la cantidad de mensajes con y sin `quiet`. ¿Quién consumió ese parámetro?
    
    <aside>
    
    En el arranque anterior, sin quiet, había muchos mensajes del kernel. 
    Con `quiet` salieron muchos menos. Lo consumió el kernel → `quiet` le dice que no imprima mensajes de información durante el arranque. No llegó a mi programa porque el kernel lo reconoció
    
    </aside>
    

---

#### **Respuestas P13 a P15 (Actividad 5)**

![image.png](image%207.png)

![image.png](image%208.png)

![image.png](image%209.png)

- P13. Compare el mensaje de panic de 5.1 con el de la Actividad 3. ¿Qué falló en cada caso y por qué el kernel no puede continuar sin PID 1?
    
    <aside>
    
    - En la Actividad 3 el mensaje fue `Unable to mount root fs on unknown-block(0,0)`. Acá el kernel ni siquiera llegó a ejecutar un programa: no se le pasó disco ni initramfs, entonces no encontró dónde buscar un sistema de archivos raíz. Se quedó sin nada que hacer.
    - En la Actividad 5.1 el mensaje fue `Attempted to kill init! exitcode=0x00000000`. Acá sí hubo un programa (`init`) que arrancó como PID 1 y funcionó bien pero terminó (`return 0`). El kernel entró en panic porque PID 1 es como el proceso jefe de todos los demás. Si PID 1 muere, el kernel no tiene quién se encargue de gestionar los procesos que queden (procesos huérfanos, señales, etc.), entonces prefiere detenerse antes que seguir en un estado roto.
    </aside>
    
- P14. Explique las diferencias de la tabla a partir de lo que cada configuración incluye.
    
    <aside>
    
    defconfig trae 1627 opciones, tinyconfig solo 525. Eso se nota en todo: 
    
    - El archivo compilado de defconfig pesa 14 MB contra 985 KB de tinyconfig.
    - defconfig tardó 11m45s en compilar y tinyconfig solo 1m44s.
    - Al arrancar, defconfig tarda 3.3 segundos y tinyconfig 1.8
    - y defconfig deja 212 MB de RAM libre mientras tinyconfig deja 246 MB. Tiene sentido: menos código compilado = archivo más chico = se carga más rápido = ocupa menos espacio en RAM.
    </aside>
    
- P15. El proyecto continúa con el kernel defconfig. Nombre tres capacidades que tinyconfig no tiene y que se necesitarán en las partes siguientes (pista: disco, sistema de archivos ext4 y red).
    
    <aside>
    
    1. **Soporte de disco** → tinyconfig no tiene controladores de disco, así que no puede acceder a un disco real
    2. **Sistema de archivos ext4** → no puede leer ni escribir en particiones ext4
    3. **Red** → no tiene controladores de red ni protocolos de red (TCP/IP)
    </aside>
    

---

#### **Tabla comparativa defconfig vs tinyconfig**

| Medida | defconfig | tinyconfig |
| --- | --- | --- |
| Tamaño de bzImage | 14 MB | 985 KB |
| Opciones dentro del kernel (`=y`) | 1627 | 525 |
| Tiempo de compilación | 11m 45s | 1m 44s |
| Tiempo de arranque (mediana) | 3.264s | 1.797s |
| Memoria disponible | 212740 KB | 246964 KB |