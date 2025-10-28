# ERPNext v15 con Módulo HRMS usando Docker Compose (Microservicios)

## 📜 Descripción

Este repositorio contiene la configuración necesaria para desplegar **ERPNext versión 15** junto con el módulo **HRMS** (Human Resource Management System) utilizando **Docker Compose**. La configuración está dividida en múltiples archivos `compose.*.yml` para una mejor organización y control, simulando una aproximación de microservicios.

## ✨ Características

* **ERPNext v15:** Versión estable y probada de ERPNext.
* **Módulo HRMS Incluido:** Integra la gestión de recursos humanos directamente.
* **Dockerizado:** Fácil de desplegar y gestionar usando Docker y Docker Compose.
* **Configuración Separada:** Archivos `compose` divididos por funcionalidad (Base de Datos, Aplicación, Workers, Configuración).
* **Volúmenes Locales:** Utiliza "bind mounts" para `./sites`, `./logs` y `./db-data`, facilitando el acceso a los datos y las copias de seguridad.
* **Scripts de Gestión:** Incluye scripts `start.sh` y `stop.sh` para simplificar el inicio, la parada y la limpieza del entorno.

## ⚙️ Prerrequisitos

* **Docker:** Asegúrate de tener Docker instalado. ([Instrucciones de instalación](https://docs.docker.com/engine/install/))
* **Docker Compose:** Necesitas Docker Compose (generalmente viene con Docker Desktop o se instala como plugin). ([Instrucciones de instalación](https://docs.docker.com/compose/install/))
* **Permisos `sudo`:** Necesitarás `sudo` para asignar permisos a las carpetas locales.
* **Git:** Para clonar el repositorio.

## 🚀 Instalación y Ejecución

1.  **Clonar el Repositorio:**
    ```bash
    git clone <URL_DE_TU_REPOSITORIO>
    cd <NOMBRE_DE_LA_CARPETA>
    ```

2.  **Revisar Configuración (Opcional):**
    * El archivo `.env` define el nombre de la imagen Docker (`IMAGE_NAME`). Puedes cambiarlo si lo deseas.
    * Dentro de `compose.setup.yml`, en el servicio `create-site`, ajusta la URL en la línea `bench --site frontend set-config host_name http://localhost:8080;` si vas a acceder a ERPNext desde una IP o dominio diferente.

3.  **Dar Permisos de Ejecución a los Scripts:**
    ```bash
    chmod +x start.sh stop.sh
    ```

4.  **Iniciar el Entorno:**
    Este script se encargará de crear la red, las carpetas locales, asignar permisos, construir la imagen y levantar todos los servicios en el orden correcto.
    ```bash
    ./start.sh
    ```
    La primera vez, la construcción de la imagen (`docker compose build`) puede tardar varios minutos. Las siguientes veces será mucho más rápido.

5.  **Acceder a ERPNext:**
    Una vez que el script termine, podrás acceder a ERPNext en tu navegador web en la dirección: `http://localhost:8080` (o la IP/dominio que hayas configurado).
    * **Usuario:** `Administrator`
    * **Contraseña:** `admin` (la definida en `compose.setup.yml`, ¡cámbiala después del primer inicio de sesión!)

## 🛑 Detener y Limpiar

Para detener todos los contenedores, eliminar los volúmenes de base de datos (`redis-queue-data`), borrar las carpetas locales (`sites`, `logs`, `db-data`) y eliminar la red, ejecuta:

```bash
./stop.sh
