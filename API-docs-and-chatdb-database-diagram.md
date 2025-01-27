# Documentación de la API

## Descripción
Esta API está diseñada para interactuar con la base de datos `chatdb` y el modelo de IA llamado **MarIA** (ollama). Permite realizar operaciones relacionadas con el análisis de imágenes y el manejo de solicitudes por parte de los usuarios.

---

## Requisitos previos
Antes de ejecutar esta API, asegúrate de cumplir con los siguientes requisitos:

1. **Base de datos**:
   - Una conexión activa con la base de datos `chatdb` configurada en `MySQL`.
   - Asegúrate de que las tablas necesarias (`Peticions`, etc.) están configuradas.

2. **Servidor de IA MarIA**:
   - La API requiere una conexión activa con el servidor de MarIA, alojado en `http://localhost:1111`.

3. **Variables de entorno**:
   - Crea un archivo `.env` con las siguientes configuraciones:
     ```plaintext
     MYSQL_HOST=<host_de_base_de_datos>
     MYSQL_DATABASE=chatdb
     MYSQL_PORT=<puerto_mysql>
     MYSQL_USER=<usuario>
     MYSQL_PASSWORD=<contraseña>
     NODE_ENV=development
     PORT=3000
     ```

---

## Instalación
1. Clona el repositorio.
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. Ejecuta el servidor:
   ```bash
   npm start
   ```

---

## Endpoints principales

### 1. Documentación de la API
- **Ruta**: `/api-docs`
- **Método**: `GET`
- **Descripción**: Accede a la documentación de la API generada con Swagger.
- **Respuesta**: Una interfaz web con la documentación.

---

### 2. Subida de imágenes
- **Ruta**: `/api/images/image`
- **Método**: `POST`
- **Descripción**: Permite subir una imagen y obtener una respuesta del modelo MarIA.
- **Headers**:
  - `Content-Type: multipart/form-data`
- **Body**:
  - `image`: Archivo de imagen a procesar.
- **Respuesta**:
  ```json
  {
    "response": "Descripción generada por el modelo MarIA",
    "error": "Mensaje de error (si ocurre)"
  }
  ```
- **Notas**:
  - El archivo se guarda en el directorio `uploads`.
  - La imagen es enviada al servidor MarIA para análisis.
  - Los datos de la petición se guardan en la tabla `Peticions`.

---

### 3. Gestión de errores
- Todos los errores son gestionados por un middleware global.
- Respuesta estándar en caso de error:
  ```json
  {
    "error": "Descripción del error"
  }
  ```

---

## Funcionalidades principales

1. **Análisis de imágenes**:
   - Convierte imágenes a Base64 y las envía al servidor de MarIA para su procesamiento.
   - Guarda el resultado junto con los metadatos en la tabla `Peticions`.

2. **Manejo de logs**:
   - Registra cada petición HTTP con detalles como método, URL, y timestamp.
   - Utiliza `winston` para la gestión de logs.

3. **Swagger**:
   - Genera una documentación interactiva de la API en `/api-docs`.

4. **Gestión de errores no controlados**:
   - Detecta errores no manejados y registra información para depuración.

---

## Arquitectura

### 1. Servidor principal (`server.js`):
   - Configura middlewares (CORS, JSON parsing, logging).
   - Define rutas principales y gestiona errores.

### 2. Rutas:
   - `chatRoutes`: Manejo de peticiones relacionadas con el chat.
   - `imageRoutes`: Subida y procesamiento de imágenes.

### 3. Base de datos:
   - Usa Sequelize para la conexión y sincronización con `MySQL`.

### 4. Conexión con MarIA:
   - La función `sendToMarIA` se encarga de enviar solicitudes al servidor alojado en `http://localhost:1111`.

---

## Representación gráfica de la arquitectura
![Diagrama de la arquitectura](https://i.pinimg.com/736x/ea/e2/2f/eae22f1c5af9e100c15cf231ee887e59.jpg)

---

## Consideraciones adicionales
- **Persistencia de datos**:
  - Las imágenes se almacenan en el servidor local (carpeta `uploads`).
  - Los metadatos se guardan en la base de datos `chatdb`.

- **Configuración de seguridad**:
  - Asegúrate de proteger el acceso al servidor y la base de datos en entornos de producción.
  - No expongas información sensible en el archivo `.env`.

---

## Autor
Desarrollado por el equipo de FerreterIA (Joan M y Xavier P).
