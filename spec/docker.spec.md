Esta configuración de *boilerplate* (plantilla) está diseñada para establecer una arquitectura de microservicios completa (Frontend, Backend, Base de Datos) orquestada con **Docker Compose**, donde **Nginx** actúa como *proxy reverso* y punto de entrada único.

La estructura jerárquica se divide en la configuración de archivos clave y los comandos necesarios para la operación.

---

## I. Estructura Jerárquica del Proyecto

La configuración asume que el proyecto principal reside en un directorio raíz (`mi-proyecto/`) y contiene subdirectorios para los servicios (`server/`, `client/`) y los archivos de orquestación (`docker-compose.yml`, `nginx.conf`).

```
mi-proyecto/
├── server/
│   ├── src/
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── client/
│   ├── ... (Archivos de la SPA construidos)
│   └── Dockerfile
├── nginx/
│   └── nginx.conf         # Configuración del proxy reverso
├── docker-compose.yml     # Orquestación de servicios
└── .env                   # Variables de entorno
```

---

## II. Configuración de Componentes

### II.A. Configuración del Backend (Node.js/TypeScript)

#### 1. Archivo `.dockerignore` (Ubicado en `backend/.dockerignore`)
Es fundamental para asegurar que las imágenes sean ligeras y mejorar los tiempos de construcción, excluyendo directorios y archivos innecesarios.

```txt
node_modules
dist          # Archivos compilados (si el build ocurre en el Dockerfile)
.git
.env
Dockerfile
docker-compose.yml
```
Excluir archivos como `node_modules` y `dist` reduce significativamente el tamaño de las imágenes.

#### 2. Archivo `Dockerfile` (Backend - Ubicado en `backend/Dockerfile`)
Se recomienda usar *multi-stage builds* y una imagen base ligera como `node:20-alpine` para optimización y seguridad.

```dockerfile
# --------------------
# STAGE 1: Build (para compilar TypeScript)
# --------------------
FROM node:20-alpine AS builder

WORKDIR /usr/src/app

# Copiar archivos de dependencias
COPY package*.json ./

# Instalar dependencias
RUN npm install

# Copiar código fuente
COPY . .

# Compilar el proyecto (ej: TypeScript a JavaScript en el directorio 'dist')
RUN npm run build # Este comando asume que existe un script 'build' en package.json

# --------------------
# STAGE 2: Producción
# --------------------
FROM node:20-alpine 

WORKDIR /usr/src/app

# Copiar solo el código compilado y las dependencias de producción
COPY --from=builder /usr/src/app/dist ./dist
COPY --from=builder /usr/src/app/node_modules ./node_modules
COPY --from=builder /usr/src/app/package.json ./package.json

# Establecer puerto interno
EXPOSE 3000

# Comando de inicio del servidor 
CMD ["npm", "run", "start"]
```

### II.B. Configuración de Nginx (Reverse Proxy)

#### 1. Archivo `nginx.conf` (Ubicado en `nginx/nginx.conf`)
Nginx debe escuchar en el puerto 80 y definir dos bloques principales de `location`:

*   **Ruta `/`**: Sirve los archivos estáticos del frontend (Build de React/Vite/SPA).
*   **Ruta `/api/`**: Redirige las peticiones al servicio `backend` utilizando su nombre definido en Docker Compose (por ejemplo, `backend:3000`).

```nginx
http {
    server {
        listen 80;

        # 1. Servir Frontend (Ruta raíz)
        location / {
            # Debe coincidir con el volumen que monta el build del frontend
            root /usr/share/nginx/html; 
            # try_files es esencial para aplicaciones SPA (Single Page Applications)
            try_files $uri $uri/ /index.html;
        }

        # 2. Proxy Reverso al Backend (Ruta API)
        location /api/ {
            # 'backend' es el nombre del servicio en docker-compose.yml
            # 3000 es el puerto interno expuesto por el backend (ver Dockerfile)
            proxy_pass http://backend:3000; 

            # Configuración de headers para el proxy
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

### II.C. Orquestación (Docker Compose)

#### 1. Archivo `docker-compose.yml`

Define los cuatro servicios interconectados (`backend`, `db`, `frontend`, `nginx`). Se utiliza una red bridge (`app-network`) para la comunicación interna.

```yaml
version: '3.8'

services:
  db:
    image: mongo:6 # Ejemplo de base de datos
    container_name: task_db
    restart: always
    volumes:
      - mongo-data:/data/db # Persistencia de datos
    networks:
      - app-network

  backend:
    build: 
      context: ./backend # Ruta al Dockerfile del backend
    container_name: task_backend
    restart: always
    env_file:
      - .env # Cargar variables de entorno
    depends_on:
      - db # Asegura que la DB se levante antes que el backend
    # NOTE: No mapeamos puertos aquí, el acceso es solo a través de Nginx
    networks:
      - app-network

  frontend:
    build:
      context: ./frontend # Ruta al Dockerfile del frontend (debe generar el build estático)
      # Nota: Este Dockerfile del frontend solo necesita generar el build estático
    container_name: task_frontend
    networks:
      - app-network

  nginx:
    image: nginx:alpine # Imagen base ligera
    container_name: task_nginx
    restart: always
    ports:
      - "80:80" # Único puerto mapeado al host
    depends_on:
      - backend
      - frontend 
    volumes:
      # Montar el archivo de configuración personalizado
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro 
      # Montar el build estático del frontend para que Nginx lo sirva
      - ./frontend/dist:/usr/share/nginx/html:ro 
    networks:
      - app-network

# Definición de Volúmenes y Redes
volumes:
  mongo-data: # Volumen para persistencia de la DB

networks:
  app-network:
    driver: bridge # Red interna para la comunicación entre contenedores
```

---

## III. Pasos y Comandos de Ejecución

Los contenedores se gestionan mediante el Cliente Docker (CLI) que interactúa con el Daemon Docker (Servidor Docker).

### III.A. Preparación Inicial

**1. Configuración de variables de entorno:**
Asegúrese de crear el archivo `.env` necesario para el backend, siguiendo el formato del `.env.example`.

### III.B. Comandos de Operación (Docker Compose)

El entorno completo se inicia con un solo comando:

| Jerarquía | Comando | Explicación | Fuente |
| :--- | :--- | :--- | :--- |
| **Inicio y Construcción** | `docker-compose up --build -d` | **Comando principal.** Construye las imágenes desde cero (`--build`), levanta todos los servicios definidos en segundo plano (`-d`) y los conecta a la red interna. | |
| **Monitoreo de Logs** | `docker-compose logs -f` | Muestra los registros (logs) de todos los servicios en tiempo real (`-f`). | |
| **Verificación de Contenedores** | `docker ps` | Lista todos los contenedores que se están ejecutando actualmente. | |
| **Detención** | `docker-compose down` | Detiene y elimina los contenedores y la red creada por `docker-compose up`. | |
| **Limpieza Completa** | `docker-compose down -v` | Detiene y elimina contenedores, redes **y los volúmenes** persistentes (como `mongo-data`). | |

### III.C. Comandos Adicionales de Docker (Troubleshooting / Mantenimiento)

| Jerarquía | Comando | Explicación | Fuente |
| :--- | :--- | :--- | :--- |
| **Acceder a un Contenedor** | `docker exec -it task_backend sh` | Abre un *shell* interactivo (`-it`) dentro del contenedor en ejecución (`task_backend`) para inspección o depuración. | |
| **Eliminar Imágenes No Usadas** | `docker image prune -a` | Elimina todas las imágenes que no están siendo utilizadas por contenedores, ayudando a ahorrar espacio en disco. | |
| **Inspeccionar Información** | `docker inspect task_backend` | Muestra información de bajo nivel sobre un contenedor (redes, variables de entorno, etc.). | |
| **Limpieza de Sistema** | `docker system prune` | Elimina todos los contenedores detenidos, redes no utilizadas, imágenes colgadas y la caché de construcción, siendo una herramienta útil de limpieza. | |