# Mi primer servidor Linux: práctica de administración de sistemas

Soy técnico de producción y estoy aprendiendo Linux para pasar a un puesto de soporte IT / sistemas. Este repositorio resume lo que practiqué armando mi propio servidor desde cero y publicando una página web en él, organizado por temas. En cada tema cuento qué hice, qué comandos usé, qué aprendí y qué problemas me aparecieron y cómo los resolví.

> **Nivel:** principiante. Todo lo que figura acá lo hice yo, paso a paso, y los errores que me fueron saliendo los diagnostiqué y los resolví.

## Índice

1. [Virtualización e instalación](#1-virtualización-e-instalación)
2. [Terminal y sistema de archivos](#2-terminal-y-sistema-de-archivos)
3. [SSH y transferencia de archivos](#3-ssh-y-transferencia-de-archivos)
4. [Usuarios, root y sudo](#4-usuarios-root-y-sudo)
5. [Permisos](#5-permisos)
6. [Paquetes y servicios](#6-paquetes-y-servicios)
7. [Despliegue de una página web](#7-despliegue-de-una-página-web)
8. [Búsqueda y diagnóstico](#8-búsqueda-y-diagnóstico)
9. [Simulacro de ticket de soporte](#9-simulacro-de-ticket-de-soporte)
10. [Tecnologías y próximos pasos](#10-tecnologías-y-próximos-pasos)

---

## 1. Virtualización e instalación

**Qué hice**
- Creé una máquina virtual con VirtualBox dentro de Windows.
- Instalé Ubuntu Server LTS de forma manual: idioma, teclado, particionado con LVM, usuario, servidor SSH.
- Configuré la red de la VM en modo puente (bridged) para que tuviera su propia IP en mi red.

**Comando**

| Comando | Para qué |
|---|---|
| `ip a` | Ver la dirección IP del servidor |

**Qué aprendí**
- Un servidor no tiene escritorio: se instala y se maneja con texto.
- Conviene elegir la versión **LTS** (soporte a largo plazo), que es la que se usa en servidores reales.
- LVM es una forma flexible de administrar el espacio en disco.

**Problemas y soluciones**

| Problema | Causa | Cómo lo resolví |
|---|---|---|
| Descargué un archivo `.vbox-extpack` en vez del instalador | Era el Extension Pack, un complemento opcional | Descargué el instalador `.exe` de "Windows hosts" |
| VirtualBox abortó con el error *"AMD is disabled in the BIOS"* | La virtualización estaba desactivada | Entré a la BIOS y activé **SVM Mode** (AMD-V) |
| El instalador se quedó varios minutos en `curtin command in-target` | Estaba instalando y descargando paquetes | Esperé sin interrumpir y terminó: apareció *Reboot Now* |

---

## 2. Terminal y sistema de archivos

**Qué hice**
- Armé estructuras de carpetas y archivos de práctica (por ejemplo, un proyecto con `index.html`, `estilos.css` y una carpeta `fotos`).
- Creé, edité, copié, moví, renombré y borré archivos, y comprobé cada resultado.

**Comandos**

| Comando | Para qué |
|---|---|
| `pwd` | Saber en qué carpeta estoy parado |
| `ls`, `ls -la`, `ls -R` | Listar; con permisos y ocultos; con subcarpetas |
| `cd carpeta`, `cd ..`, `cd ~` | Entrar, subir un nivel, volver a mi carpeta personal |
| `mkdir` | Crear carpetas |
| `touch` | Crear archivos vacíos |
| `nano` | Crear y editar archivos de texto |
| `cat` | Leer un archivo |
| `cp` | Copiar |
| `mv` | Mover y renombrar |
| `rm`, `rm -r` | Borrar archivos y carpetas |

**Qué aprendí**
- Los comandos actúan **en la carpeta donde estoy parado**, así que conviene mirar el prompt o usar `pwd`.
- El sistema de archivos es un árbol con **una sola raíz (`/`)**, a diferencia de Windows, que tiene unidades como `C:` y `D:`. La barra `/` también separa carpetas dentro de una ruta.
- Linux distingue mayúsculas de minúsculas: `Notas.txt` y `notas.txt` son archivos distintos. Lo mismo pasa con las opciones: `ls -R` y `ls -r` hacen cosas diferentes.
- `rm` no tiene papelera: lo que se borra no se recupera.
- La extensión (`.txt`) es solo parte del nombre, no define qué es el archivo.

**Problemas y soluciones**

| Problema | Causa | Cómo lo resolví |
|---|---|---|
| Quise mover un archivo a otra carpeta con `mv` y en cambio se renombró | La carpeta destino no estaba en la ruta donde yo estaba parado, y `mv` interpreta "destino inexistente" como "nuevo nombre" | Usé la ruta correcta (`mv archivo ../backups/`) y devolví el nombre original al archivo |
| Intenté `help mv` y no funcionó | `help` no sirve para comandos externos | Usé `mv --help` y `man mv` |
| Armé los archivos de un ejercicio y no aparecían dentro de la carpeta del proyecto | Los había creado antes de entrar con `cd`, así que quedaron sueltos en mi carpeta personal | Los moví adentro con `mv index.html estilos.css fotos proyecto/` y verifiqué con `ls -R` |

---

## 3. SSH y transferencia de archivos

**Qué hice**
- Me conecté al servidor por SSH desde PowerShell, como se administra un servidor remoto real.
- Subí una carpeta con mi página web desde Windows al servidor con `scp`.

**Comandos**

| Comando | Para qué |
|---|---|
| `ssh usuario@IP` | Conectarme al servidor |
| `exit` | Cerrar la sesión y volver a Windows |
| `scp -r carpeta usuario@IP:/tmp/` | Subir una carpeta al servidor |

**Qué aprendí**
- SSH es la forma estándar de manejar servidores: lo que escribo en PowerShell se ejecuta en el servidor.
- La primera conexión pide aceptar la huella (fingerprint) del servidor; SSH la guarda para avisar si algún día cambia.
- Hay que saber **en qué máquina estoy**: el prompt `PS C:\...>` es Windows y `usuario@servidor:~$` es el servidor.
- `scp` se ejecuta desde la PC de origen, no desde el servidor.

**Problemas y soluciones**

| Problema | Causa | Cómo lo resolví |
|---|---|---|
| `scp` devolvía *"No such file or directory"* | PowerShell estaba parado **dentro** de la carpeta del proyecto, no afuera | Subí un nivel con `cd ..`, comprobé con `dir` y repetí el comando |
| El `scp` terminó en *"Connection closed"* y los archivos no estaban en el servidor | La conexión se cortó al aceptar la huella por primera vez | Entré por SSH, verifiqué con `ls /tmp/...`, vi que no había nada y repetí el `scp`, que esta vez subió todo |

---

## 4. Usuarios, root y sudo

**Qué hice**
- Trabajé con un usuario común y usé `sudo` para las tareas de administrador.
- Identifiqué quién era el dueño de cada archivo y qué usuario ejecuta el servidor web.

**Comando**

| Comando | Para qué |
|---|---|
| `sudo comando` | Ejecutar una tarea puntual como administrador |

**Qué aprendí**
- **`root`** es el superusuario: puede hacer cualquier cosa en el sistema. Por eso se usa `sudo` solo cuando hace falta.
- Cada archivo tiene un **dueño** y un **grupo**, y los servicios corren con sus propios usuarios (nginx usa `www-data`).
- Que un servicio no pueda leer un archivo suele ser un problema de dueño o de permisos.

---

## 5. Permisos

**Qué hice**
- Leí y modifiqué permisos de archivos y carpetas.
- Corregí los permisos de una carpeta de mi sitio web.

**Comandos**

| Comando | Para qué |
|---|---|
| `ls -l` / `ls -la` | Ver permisos, dueño y tamaño |
| `chmod 755` | Permisos estándar para carpetas |
| `chmod 644` | Permisos estándar para archivos |
| `find ... -type d -exec chmod 755 {} \;` | Aplicar permisos a todas las carpetas de un directorio |

**Qué aprendí**
- En `drwxr-xr-x`, la primera letra indica el tipo (`d` = carpeta) y después hay tres grupos: dueño, grupo y otros.
- Cada permiso suma un valor: lectura (`r`) = 4, escritura (`w`) = 2, ejecución (`x`) = 1. Por eso 755 y 644 son combinaciones de esos números.
- En una **carpeta**, el permiso `x` significa poder **entrar**.

**Problemas y soluciones**

| Problema | Causa | Cómo lo resolví |
|---|---|---|
| Las imágenes de mi página no se veían | La carpeta `assets` quedó con permisos que solo dejaban entrar a `root`; nginx no podía leerla | Confirmé el problema con `ls -la` (el `ls` daba *"permiso denegado"*) y apliqué `chmod 755` a las carpetas y `chmod 644` a los archivos con `find` |

---

## 6. Paquetes y servicios

**Qué hice**
- Actualicé el sistema operativo.
- Instalé nginx y comprobé que el servicio estuviera funcionando.

**Comandos**

| Comando | Para qué |
|---|---|
| `sudo apt update && sudo apt upgrade -y` | Actualizar la lista de paquetes y el sistema |
| `sudo apt install nginx -y` | Instalar un programa |
| `systemctl status nginx` | Ver si un servicio está activo |
| `sudo poweroff` | Apagar el servidor |

**Qué aprendí**
- `apt` es el gestor de paquetes de Ubuntu y Debian: instala y actualiza software desde repositorios.
- Un **servicio** es un programa que corre en segundo plano, como el servidor web.
- Para confirmar que algo funciona, no alcanza con instalarlo: hay que verificar su estado y probarlo desde el navegador.

---

## 7. Despliegue de una página web

**Qué hice**
- Publiqué una página web de práctica en mi servidor: la subí con `scp`, la copié a la carpeta que sirve nginx y la abrí desde el navegador de Windows.

**Comando**

| Comando | Para qué |
|---|---|
| `sudo cp -r /tmp/carpeta/* /var/www/html/` | Copiar los archivos del sitio a la carpeta de nginx |

**Qué aprendí**
- El flujo completo de un despliegue simple: **subir, copiar, ajustar permisos y verificar**.
- Se sube primero a `/tmp` y después se copia con `sudo` porque `/var/www/html` pertenece al administrador.
- Para ver cambios en el navegador conviene refrescar con `Ctrl + F5`, para evitar la versión guardada en caché.

---

## 8. Búsqueda y diagnóstico

**Comandos**

| Comando | Para qué |
|---|---|
| `grep texto archivo` | Buscar texto dentro de un archivo |
| `find` | Buscar archivos o aplicar acciones sobre ellos |
| `comando --help` / `man comando` | Consultar la ayuda de un comando |

**Cómo diagnostico un problema**
1. Leo el mensaje de error completo antes de tocar nada.
2. Confirmo **dónde estoy parado** (`pwd`, prompt) y **en qué máquina** (Windows o servidor).
3. Verifico qué existe realmente con `ls`, `ls -la` o `ls -R`.
4. Reviso permisos y nombres (mayúsculas, rutas).
5. Aplico una sola corrección y vuelvo a probar.

Esa secuencia me sirvió para resolver todos los problemas descriptos arriba.

---

## 9. Simulacro de ticket de soporte

Para practicar cómo se trabaja en soporte, armé un simulacro en mi propio servidor: provoqué una falla y la resolví como si me hubiera llegado un ticket de un cliente. Lo documento completo porque muestra tanto el diagnóstico como la comunicación con el cliente.

> **Aclaración:** es un ejercicio de práctica en una VM propia. El cliente y el mensaje son simulados.

### El ticket

> **Ticket #1 | Prioridad: media**
> **Mensaje del cliente:** "Hace un rato quise abrir la página del servidor y me aparece un error, no puedo ver nada. Ayer andaba bien. ¿Pueden revisar?"

### Diagnóstico paso a paso

| Paso | Qué verifiqué | Comando | Resultado |
|---|---|---|---|
| 1 | Que el servidor responda en la red | `ping IP` | Responde |
| 2 | Que pueda entrar al servidor | `ssh usuario@IP` | Entra |
| 3 | Que el servicio web esté activo | `systemctl status nginx` | `active (running)` |
| 4 | Qué pedidos llegan y cómo responde | `sudo tail /var/log/nginx/access.log` | Los pedidos llegan y el servidor responde **403** |
| 5 | Por qué falla | `sudo tail /var/log/nginx/error.log` | `open() ... failed (13: Permission denied)` sobre un archivo concreto |
| 6 | Permisos del archivo | `ls -la /var/www/html` | El archivo tenía `----------` (ningún permiso para nadie) |

### Causa

El archivo `/var/www/html/index.nginx-debian.html` quedó sin ningún permiso de lectura. Nginx corre con su propio usuario y no podía leerlo, así que respondía **403** a cada visita.

### Solución

```
sudo chmod 644 /var/www/html/index.nginx-debian.html
```

- **Antes:** `----------`
- **Después:** `-rw-r--r--`
- Hizo falta `sudo` porque el archivo pertenece a `root`.

### Verificación

Recargué la página con Ctrl + F5 y revisé el `access.log`. El historial cuenta lo que pasó:

| Hora | Código | Qué pasó |
|---|---|---|
| 17:54 | 200 | La página funcionaba |
| 18:17 a 19:36 | 403 | La página estaba rota |
| 19:58 | 200 | Después de la corrección, vuelve a funcionar |

### Registro de cambios

| Cambio | Relacionado con el ticket |
|---|---|
| `sudo chmod 644` sobre el archivo afectado | Sí, es la solución |
| Ajuste manual de la hora del servidor (estaba atrasada) | No |
| `sudo apt update` | No |

**Pendientes:** el reloj del servidor no se sincroniza solo y queda para revisar; también falta investigar por qué el archivo quedó sin permisos.

### Respuesta al cliente

> Hola, gracias por avisarnos. Revisamos y encontramos el problema: un archivo de la página había quedado configurado de forma que el servidor no podía mostrarlo, y por eso te aparecía el error. Ya lo corregimos y la página vuelve a abrir con normalidad. Si querés, probá recargarla y fijate si te funciona; si te sigue dando error, avisame y lo vemos enseguida.

Sin términos técnicos, explica qué pasó, avisa que está resuelto y le dice al cliente qué hacer para confirmarlo.

### Lo que aprendí

- **Primero mirar, después tocar.** En este ticket cambié cosas antes de ver el error, y no hacía falta: el `error.log` indicaba la causa exacta. Cada cambio de más puede confundir el diagnóstico o traer problemas nuevos.
- **Los logs cuentan la historia, y la hora importa.** Con la hora correcta se puede cruzar lo que dice el cliente con lo que registró el servidor. Si no aparece ninguna línea a esa hora, el pedido no llegó al servidor.
- **Cada código apunta a un lugar distinto:** 403 y 404 señalan permisos o archivos, 5xx señala un problema dentro del servidor.
- **Anotar cada cambio:** qué se tocó, cuándo y por qué, incluso lo que no tiene que ver con el ticket.
- **Explicarle al cliente en su idioma** es parte del trabajo.

---

## 10. Tecnologías y próximos pasos

**Tecnologías:** `Ubuntu Server LTS` · `VirtualBox` · `SSH` · `nginx` · `apt` · `Bash` · `PowerShell` · `Logs` · `Permisos`

**Próximos pasos**
- Seguir con un ticket de soporte simulado por día (espacio en disco, usuarios nuevos, problemas de SSH, red, servicios que no arrancan).
- Practicar creación de usuarios y grupos (`adduser`, `chown`) y manejo de servicios (`systemctl start/stop/restart`).
- Aprender bash scripting para automatizar tareas.
- Repetir este ejercicio en un servidor en la nube para publicar la página en internet.
- Estudiar redes básicas y avanzar hacia una certificación de Linux.
