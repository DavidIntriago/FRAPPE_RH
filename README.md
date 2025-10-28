# ERPNext v15 con Módulo HRMS usando Docker Compose (Microservicios)


Este repositorio contiene la configuración necesaria para desplegar **ERPNext versión 15** junto con el módulo **HRMS** (Human Resource Management System) utilizando **Docker Compose**. La configuración está dividida en múltiples archivos `compose.*.yml` para una mejor organización y control, simulando una aproximación de microservicios.

## Instalación y Ejecución

1.  **Clonar el Repositorio:**
    ```bash
    git clone <URL_DE_TU_REPOSITORIO>
    cd <NOMBRE_DE_LA_CARPETA>
    ```

2.  **Revisar Configuración (Opcional):**
    * Puedes crear un archivo `.env` para definir `IMAGE_NAME=erpnext-con-hrms:latest` o exportar la variable (`export IMAGE_NAME=...`) antes de ejecutar compose. Si no, deberás reemplazar `${IMAGE_NAME}` manualmente en los archivos `.yml`.
    * Dentro de `compose.setup.yml`, en el servicio `create-site`, ajusta la URL en la línea `bench --site frontend set-config host_name http://localhost:8080;` si vas a acceder a ERPNext desde una IP o dominio diferente.

3.  **Preparar Carpetas y Permisos:**
    Antes de iniciar los contenedores, debes crear las carpetas locales y asignarles los permisos correctos. **Ejecuta estos comandos en la carpeta raíz del proyecto**:
    ```bash
    # Crear las carpetas
    mkdir -p ./sites ./logs ./db-data

    # Asignar permisos para Frappe/ERPNext (UID 1000)
    sudo chown -R 1000:1000 ./sites ./logs

    # Asignar permisos para MariaDB (UID 999)
    sudo chown -R 999:999 ./db-data
    ```

4.  **Iniciar el Entorno:**
    Usa Docker Compose para construir la imagen (la primera vez) y levantar todos los servicios definidos en el archivo `docker-compose.yml` principal (que incluye los demás).
    ```bash
    docker compose up --build -d
    ```
    * `--build`: Necesario la primera vez o si modificas el `Dockerfile`.
    * `-d`: Para ejecutar en segundo plano (detached).

    La primera vez, la construcción de la imagen y la creación del sitio pueden tardar varios minutos.

5.  **Acceder a ERPNext:**
    Una vez que los contenedores estén corriendo, podrás acceder a ERPNext en tu navegador web en la dirección: `http://localhost:8080` (o la IP/dominio que hayas configurado).
    * **Usuario:** `Administrator`
    * **Contraseña:** `admin` (la definida en `compose.setup.yml`, ¡cámbiala después del primer inicio de sesión!)

## 🛑 Detener y Limpiar

Para detener todos los contenedores y **eliminar permanentemente todos los datos** (incluyendo base de datos, sitios, logs):

1.  **Detener Contenedores y Eliminar Volúmenes "Named":**
    Este comando detiene y elimina los contenedores y redes, y también borra los volúmenes gestionados por Docker (como `redis-queue-data`).
    ```bash
    docker compose down -v
    ```

2.  **Eliminar Carpetas Locales:**
    Borra manualmente las carpetas de datos locales. **¡Cuidado! Esto borra todos tus datos.**
    ```bash
    sudo rm -rf ./sites ./logs ./db-data
    ```

