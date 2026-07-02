# Instalación de n8n y Primer Workflow "Hola Mundo"

**Integrante:** Heiling Gisselle Leon Bernal

Instalación de n8n y construcción de un primer flujo de automatización ("Hola Mundo"), documentando el proceso completo, incluyendo el intento inicial fallido con npm y la instalación final exitosa con Docker.

---

## Índice

1. [Método de instalación](#método-de-instalación)
2. [Requisitos previos](#requisitos-previos)
3. [Quick Start](#quick-start)
4. [Proceso de instalación](#proceso-de-instalación)
5. [Workflow "Hola Mundo"](#workflow-hola-mundo)
6. [Evidencias](#evidencias)
7. [Reflexión técnica](#reflexión-técnica)
8. [Estructura del repositorio](#estructura-del-repositorio)
9. [Resultado final](#resultado-final)

---

## Método de instalación

Instalación final con **Docker Desktop** y **Docker Compose**.

Antes de llegar a esta opción intenté instalar n8n de forma local con **Node.js y npm**, pero tuve varios errores de compatibilidad que me llevaron a cambiar de estrategia (el detalle completo está en la sección de Problemas encontrados). Docker terminó siendo la opción más estable porque no depende de versiones de Node ni de herramientas de compilación en Windows.


## Requisitos previos

- Windows 10/11
- Docker Desktop instalado
- WSL2 habilitado y actualizado
- Git (opcional, para subir el repositorio)
- Conexión a internet para descargar imágenes de Docker

## Quick Start

Para levantar el proyecto directamente:

```bash
git clone <url-del-repositorio>
cd n8n-docker
docker compose up -d
```

Luego abre [http://localhost:5678](http://localhost:5678) en el navegador y crea tu cuenta de propietario (owner account) la primera vez.

---

## Proceso de instalación

Documento aquí todo el proceso real que seguí, con los dos intentos: primero npm (que no funcionó) y luego Docker (que sí funcionó).

### Intento 1: Instalación local con Node.js y npm

#### 1. Error de compatibilidad con Node 26

Al intentar instalar n8n con npm, tenía instalada la versión más reciente de Node (Node 26), y me aparecieron errores de compilación relacionados con `node-gyp`, Visual Studio y MSBUILD.

**Causa:** n8n no es compatible con Node 26. Las versiones recomendadas son Node 18 LTS o Node 20 LTS.

![imagen 1](image/1.png)

#### 2. Windows sin herramientas de compilación

Muchos módulos de n8n necesitan compilar código nativo, y Windows requiere Build Tools, Windows SDK y MSVC para hacerlo. Como no los tenía instalados, `node-gyp` fallaba.
![imagen 2](image/2.png)

#### 3. Error 1603 al instalar Node con winget

Intenté instalar Node 18 LTS desde la terminal con:

```powershell
winget install OpenJS.NodeJS.LTS
```

Esto arrojó el **error 1603**, que indica que Windows bloqueó la instalación del MSI (por otra instalación de Node activa, archivos bloqueados o permisos insuficientes).

**Solución intentada:** desinstalar cualquier Node previo y reinstalar en modo silencioso:

```powershell
winget uninstall OpenJS.NodeJS
winget install OpenJS.NodeJS.LTS --silent --accept-package-agreements --accept-source-agreements
```

![imagen 3](image/3.png)


#### 4. Decisión: cambiar a Docker

Después de varios intentos fallidos con npm y build tools, decidí cambiar de estrategia e instalar n8n con **Docker**, ya que no depende de Node.js en el sistema operativo ni de herramientas de compilación (Docker ya trae todo el entorno necesario dentro del contenedor).

---

### Intento 2: Instalación con Docker (exitosa)

#### 1. Instalación de Docker Desktop

Descargué Docker Desktop desde la página oficial, seleccionando la versión **Windows – AMD64** (correcta para cualquier PC con procesador Intel o AMD de 64 bits; AMD64 es el nombre del estándar, no depende de la marca del procesador).

![imagen 4](image/4.png)

Durante la instalación elegí **"All-users installation"**, ya que instala Docker para todo el sistema y evita errores posteriores como "docker no se reconoce como un comando".

![imagen 5](image/5.png)


#### 2. Error: "docker no se reconoce como un comando"

Al ejecutar `docker --version` en PowerShell antes de reiniciar el equipo, el sistema no reconocía el comando.

**Causa:** Docker Desktop pide reiniciar Windows para activar WSL2, Docker Engine, Docker Compose y la integración con la terminal.

**Solución:** reinicié el equipo y volví a probar el comando.

#### 3. Error: WSL desactualizado ("La operación solicitada requiere elevación")

Docker intentó usar WSL2, pero WSL estaba desactualizado y, al no ejecutarse con permisos de administrador, no pudo actualizarse.

**Solución:**

```powershell
# PowerShell como administrador
wsl --update
wsl --install
```
![imagen 6](image/6.png)

Y reinicié el equipo nuevamente (paso obligatorio para que Docker terminara de activarse).

#### 4. Verificación de Docker funcionando

```powershell
docker --version
```

Resultado:

```
Docker version 29.6.1
```
![imagen 7](image/7.png)

#### 5. Pantalla de inicio de sesión de Docker Desktop

Al abrir Docker Desktop por primera vez apareció la pantalla de login. Seleccioné **"Skip"**, ya que no es necesario iniciar sesión ni tener cuenta para usar Docker de forma local.
![imagen 8](image/8.png)
#### 6. Warning: `version` obsoleto en docker-compose.yml

Docker mostró:

```
the attribute `version` is obsolete
```

**Solución:** eliminé la línea `version: '3.1'` del archivo. El `docker-compose.yml` final quedó así:

```yaml
services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=admin123
      - N8N_HOST=localhost
      - N8N_PORT=5678
    volumes:
      - ./n8n_data:/home/node/.n8n
```

#### 7. Error: Docker daemon no estaba corriendo

Al ejecutar `docker compose up -d`, apareció:

```
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
```

**Causa:** el motor de Docker Desktop (Docker daemon / Docker Engine Linux) no había iniciado.

**Solución:**
1. Abrí Docker Desktop y esperé a que dijera "Docker is running"
2. Fui a `Settings → Resources → WSL Integration`
3. Activé la integración con mi distro de WSL (Ubuntu)
4. Apliqué los cambios con "Apply & Restart"
5. Verifiqué con `docker info`, que ya mostró los plugins y la configuración correctamente

![imagen 11](image/11.png)

#### 8. Levantar n8n con Docker

```bash
cd n8n-docker
docker compose up -d
docker ps
```

El contenedor apareció corriendo correctamente:

```
n8n-docker-n8n-1   n8nio/n8n   Up   0.0.0.0:5678->5678/tcp
```
![imagen 10](image/10.png)
#### 9. Abrir n8n y crear cuenta

Abrí [http://localhost:5678](http://localhost:5678). En lugar de pedir usuario/contraseña de autenticación básica, n8n mostró la pantalla de **creación de cuenta de propietario** (owner account), que es el modo de autenticación interno por defecto. Completé el formulario con correo, nombre, apellido y una contraseña que cumpliera los requisitos (mínimo 8 caracteres, un número y una mayúscula).

---
![imagen 12](image/12.png)

## Workflow "Hola Mundo"

El objetivo era construir un flujo con un **Trigger Manual** y un nodo que generara un mensaje de salida.

![imagen 13](image/13.png)

### Construcción paso a paso

1. Desde el dashboard de bienvenida, hice clic en **"Construir un flujo de trabajo"**.
2. En el editor, agregué primero un nodo **Código** y probé un código de prueba. Como el flujo no tenía datos de entrada, usé:

```javascript
return [{ mensaje: "Hola Heiling, n8n está funcionando!" }];
```

3. Ejecuté el nodo con **"Ejecutar paso"** y confirmé la salida con el mensaje.
4. Volví a la vista general del flujo y agregué un nodo **Manual Trigger** antes del nodo de código.
5. Conecté **Manual Trigger → Código** arrastrando desde el conector del trigger hasta el nodo de código.
6. Ejecuté el flujo completo desde el Manual Trigger.

![imagen 14](image/14.png)


### Nodos utilizados

| Nodo | Función |
|------|---------|
| **Manual Trigger** | Inicia el flujo al hacer clic en "Ejecutar flujo de trabajo" |
| **Código (JavaScript)** | Genera el mensaje de salida |

**Conexión:** `Manual Trigger → Código`

**Resultado de ejecución:** el flujo corrió correctamente y generó 1 artículo → 1 ítem, mostrando el mensaje `"Hola Heiling, n8n está funcionando!"`.

---

## Evidencias

Capturas incluidas en la carpeta [`/capturas`](./capturas):

- Docker Desktop instalado y corriendo ("Docker is running")
- Verificación de `docker --version` y `docker info`
- n8n abierto en el navegador (pantalla de creación de cuenta)
- Dashboard de bienvenida de n8n
- Nodo de Código ejecutado con el mensaje de salida
- Workflow completo con Manual Trigger y nodo de Código conectados
- Ejecución exitosa del flujo (1 artículo → 1 ítem)

> Ejemplo de cómo enlazar una captura una vez esté en el repo:
> `![Workflow completo](./capturas/workflow-completo.png)`

---

## Reflexión técnica

**¿Qué fue lo más difícil de la instalación?**
Sin duda el primer intento con Node.js y npm: tenía instalada una versión de Node demasiado nueva (Node 26), incompatible con n8n, lo que generaba errores de compilación con `node-gyp` y herramientas de build de Windows. Después de varios intentos fallidos —incluyendo un error 1603 al reinstalar Node por terminal— decidí cambiar a Docker. Ya en Docker, el mayor obstáculo fue que WSL estaba desactualizado y Docker Engine no arrancaba (error de conexión al daemon), lo que resolví actualizando WSL con permisos de administrador y activando la integración WSL en Docker Desktop.

**¿Qué ventajas tiene n8n?**
- Es visual y fácil de usar
- Permite automatizar procesos sin programar
- Se integra con cientos de servicios
- Es open source
- Permite usar código cuando es necesario

**¿Qué diferencia encontré entre Docker y una instalación local?**
La instalación local con npm depende directamente de la versión de Node instalada en el sistema y de herramientas de compilación nativas de Windows, lo cual generó varios errores en mi caso. Docker, en cambio, trae su propio entorno Linux con todas las dependencias correctas ya resueltas, por lo que evita por completo los problemas de versiones de Node, `node-gyp` y build tools. Es más estable, más profesional y más fácil de levantar o apagar sin afectar el resto del sistema.

**¿Para qué casos reales usaría automatización?**
- Enviar correos automáticos
- Gestionar pedidos
- Notificaciones a clientes
- Integración con WhatsApp o Telegram
- Procesar datos sin intervención manual

**¿Qué me gustaría automatizar en el futuro?**
Procesos de mi emprendimiento: pedidos, inventario, mensajes automáticos y recordatorios a clientes.

---

## Estructura del repositorio

```
.
├── README.md
├── docker-compose.yml
├── image/
└── n8n_data/
```

---

## Resultado final

- n8n funcionando correctamente con Docker
- Workflow funcional "Hola Mundo" con Manual Trigger + nodo de Código
- Proceso de instalación documentado, incluyendo el intento fallido con npm y la solución final con Docker
- Errores reales documentados con su causa y solución (Node 26 incompatible, error 1603, WSL desactualizado, daemon de Docker inactivo, warning de `version` obsoleta)
- Reflexión técnica completada
- Repositorio organizado y listo para entrega