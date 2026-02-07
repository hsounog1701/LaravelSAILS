# Práctica: Entorno de desarrollo de Laravel con contenedores

**Autor:** Fernando Raya  
**Fecha de realización:** 07/02/2026

---

## Índice

1. [Requisitos Previos](#requisitos-previos)
2. [Creación del Proyecto](#creación-del-proyecto)
3. [Configuración Inicial](#configuración-inicial)
4. [Gestión de Contenedores](#gestión-de-contenedores)
5. [Verificación del Entorno](#verificación-del-entorno)
6. [Comandos Útiles](#comandos-útiles)

---

## 1. Requisitos Previos

Antes de comenzar la práctica, es necesario tener instalados los siguientes componentes:

- Docker Desktop (en ejecución)
- WSL 2 (si se utiliza Windows)
- Terminal o consola de comandos (PowerShell, CMD o WSL)

### Verificación de Docker

Para verificar que Docker está instalado correctamente, ejecutar:

```bash
docker --version
```

**CAPTURA 1:** Versión de Docker instalada

![Captura 1](imgs/image1.png)

---

## 2. Creación del Proyecto

### Paso 1: Navegar al directorio de trabajo

Primero, acceder al directorio donde se desea crear el proyecto:

```powershell
cd C:\Users\Wágor\Desktop\LaravelSAIL5\proyectos-laravel
```

**CAPTURA 2:** Directorio de trabajo

![Captura 2](imgs/image2.png)

---

### Paso 2: Crear el scaffolding del proyecto

En Windows con PowerShell, ejecutar el siguiente comando:

```powershell
Invoke-WebRequest -Uri "https://laravel.build/mi-proyecto-laravel" -OutFile "install.sh"; bash install.sh; Remove-Item install.sh
```

Este comando:
- Descarga el script de instalación de Laravel
- Lo ejecuta con bash
- Elimina el archivo temporal

El proceso descargará una imagen de Docker con PHP y Composer, creará la estructura del proyecto y descargará todas las dependencias necesarias.

**Nota:** Este proceso puede tardar varios minutos dependiendo de la conexión a internet.

**CAPTURA 3:** Proceso de instalación completado

![Captura 3](imgs/image3.png)

---

### Paso 3: Verificar la estructura del proyecto

Acceder al directorio del proyecto y listar los archivos:

```powershell
cd mi-proyecto-laravel
dir
```

Se deben visualizar las siguientes carpetas y archivos principales:
- `app/` - Código de la aplicación
- `config/` - Archivos de configuración
- `database/` - Migraciones y seeders
- `public/` - Archivos públicos
- `resources/` - Vistas y assets
- `routes/` - Definición de rutas
- `vendor/` - Dependencias de Composer
- `.env` - Variables de entorno
- `artisan` - CLI de Laravel
- `docker-compose.yml` - Configuración de Docker

**CAPTURA 4:** Estructura de archivos del proyecto

![Captura 4](imgs/image4.png)

---

## 3. Configuración Inicial

### Paso 4: Verificar Docker Desktop

Antes de iniciar los contenedores, asegurarse de que Docker Desktop está en ejecución:
- Buscar el icono de Docker en la barra de tareas
- Debe indicar "Docker Desktop is running"

---

### Paso 5: Iniciar Laravel Sail

Laravel Sail es una interfaz de línea de comandos para interactuar con el entorno Docker de Laravel.

Para iniciar los contenedores por primera vez:

```powershell
bash vendor/bin/sail up -d
```

El parámetro `-d` ejecuta los contenedores en segundo plano (detached mode).

**Nota importante:** La primera ejecución tardará entre 5-15 minutos porque debe:
- Descargar las imágenes Docker necesarias (PHP, MySQL, Redis, Mailpit)
- Construir el contenedor personalizado de Laravel
- Configurar la red y volúmenes de Docker

**CAPTURA 5:** Contenedores iniciándose por primera vez

![Captura 5](imgs/image5.png)

---

## 4. Gestión de Contenedores

### Paso 6: Verificar contenedores activos

Para listar todos los contenedores en ejecución:

```powershell
docker ps
```

Se deben visualizar los siguientes contenedores:
- `mi-proyecto-laravel-laravel.test-1` - Aplicación Laravel con PHP
- `mi-proyecto-laravel-mysql-1` - Base de datos MySQL
- `mi-proyecto-laravel-redis-1` - Sistema de caché Redis
- `mi-proyecto-laravel-mailpit-1` - Servidor de correo de prueba

Todos deben estar en estado "Up".

**CAPTURA 6:** Contenedores activos

![Captura 6](imgs/image6.png)

---

### Paso 7: Ejecutar migraciones de base de datos

Las migraciones crean las tablas iniciales en la base de datos:

```powershell
bash vendor/bin/sail artisan migrate
```

Este comando ejecutará todas las migraciones pendientes y creará las tablas necesarias (usuarios, sesiones, cache, etc.).

**CAPTURA 7:** Migraciones ejecutadas exitosamente

![Captura 7](imgs/image7.png)

---

## 5. Verificación del Entorno

### Paso 8: Acceder a Laravel desde el navegador

Abrir un navegador web y acceder a:

```
http://localhost
```

Se debe visualizar la página de bienvenida oficial de Laravel con:
- Logo de Laravel
- Diseño moderno con fondo degradado
- Enlaces a "Documentation" y "Laracasts"

**CAPTURA 8:** Página de bienvenida de Laravel

![Captura 8](imgs/image8.png)

---

### Paso 9: Ejecutar comandos Artisan

Artisan es la interfaz de línea de comandos incluida con Laravel.

Verificar la versión de Laravel instalada:

```powershell
bash vendor/bin/sail artisan --version
```

Listar todas las rutas disponibles:

```powershell
bash vendor/bin/sail artisan route:list
```

**CAPTURA 9:** Comandos Artisan ejecutados

![Captura 9](imgs/image9.png)

---

## 6. Comandos Útiles

### Detener los contenedores

Para detener todos los contenedores cuando se termina de trabajar:

```powershell
bash vendor/bin/sail stop
```

Verificar que se han detenido:

```powershell
docker ps
```

La lista debe estar vacía o no mostrar contenedores de este proyecto.

**CAPTURA 10:** Contenedores detenidos

![Captura 10](imgs/image10.png)

---

### Reiniciar los contenedores

Para volver a iniciar el entorno de desarrollo:

```powershell
bash vendor/bin/sail up -d
```

Esta vez será mucho más rápido porque las imágenes ya están descargadas.

Verificar:

```powershell
docker ps
```

**CAPTURA 11:** Contenedores reiniciados

![Captura 11](imgs/image11.png)

---

### Tabla de comandos principales

| Acción | Comando |
|--------|---------|
| Iniciar contenedores | `bash vendor/bin/sail up -d` |
| Detener contenedores | `bash vendor/bin/sail stop` |
| Ver contenedores activos | `docker ps` |
| Ejecutar migraciones | `bash vendor/bin/sail artisan migrate` |
| Ejecutar comandos Artisan | `bash vendor/bin/sail artisan [comando]` |
| Instalar dependencias Composer | `bash vendor/bin/sail composer install` |
| Ver logs en tiempo real | `bash vendor/bin/sail logs` |
| Acceder al contenedor | `bash vendor/bin/sail shell` |
| Ejecutar tests | `bash vendor/bin/sail test` |

---

## Configuración adicional para Podman

Si se utiliza Podman en lugar de Docker, realizar los siguientes ajustes:

### Activar el servicio de podman.socket

```bash
systemctl --user enable --now podman.socket
```

### Cambiar puerto por defecto

Editar el archivo `.env` del directorio del proyecto y modificar o añadir:

```
APP_PORT=8080
```

### Establecer identificador de usuario y grupo

Obtener los identificadores:

```bash
id -u
id -g
```

Añadir al archivo `.env`:

```
WWWUSER=1000
WWWGROUP=1000
```

Ajustar los valores según los identificadores obtenidos.

---
