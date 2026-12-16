# Actividad 5 - Diseño Web II

## Lista de tareas e integración de inteligencia artificial local con Ollama

### 1. Descripción del proyecto

Aplicación web desarrollada con Vue 3 que permite gestionar tareas y conversar con un modelo de inteligencia artificial ejecutado localmente mediante Ollama.

El proyecto parte de Todo-List Vue 3 + Composition API y fue modificado para incorporar un asistente de IA, mejorar su diseño visual y adaptar su funcionamiento al español.

### 2. Repositorios

**Proyecto original:**
https://github.com/mukhlisakhusanboyeva/Todo-List

**Repositorio personal:**
https://github.com/joelcespedes2009-sys/actividad5-disenoweb2-Salazar

### 3. Tecnologías utilizadas

- Vue 3 y Composition API.
- JavaScript.
- CSS3.
- Vite.
- LocalStorage.
- Ollama y su API nativa.

### 4. Modelo de inteligencia artificial

Modelo utilizado: `qwen3.5:0.8b`

Para descargarlo:

```bash
ollama pull qwen3.5:0.8b
```

Para iniciar Ollama:

```bash
ollama serve
```

Ollama utiliza el puerto `11434`.

### 5. Instalación y ejecución

Clonar el repositorio:

```bash
git clone https://github.com/joelcespedes2009-sys/actividad5-disenoweb2-Salazar.git
cd actividad5-disenoweb2-Salazar
```

Instalar dependencias:

```bash
npm install
```

Iniciar Vue:

```bash
npm run dev
```

Generar la versión de producción:

```bash
npm run build
```

### 6. Integración con Ollama

La aplicación utiliza `fetch()` para comunicarse con la API nativa de Ollama mediante el endpoint `/api/chat`.

La integración utiliza el modelo `qwen3.5:0.8b` y permite:

- Enviar preguntas al asistente.
- Recibir respuestas del modelo local.
- Mostrar un indicador de generación de respuesta.
- Mantener el historial de conversación durante la sesión.
- Limpiar el chat.
- Mostrar mensajes de error cuando no se puede establecer la conexión.

Para las pruebas en el laboratorio se configuró el servidor Ollama en `172.25.4.241:11434` y la aplicación web en:

`http://172.25.4.241:8080/actividad5/`

Esta dirección corresponde al entorno de laboratorio y puede cambiar según la red.

### 7. Funcionalidades de las tareas

- Crear tareas.
- Eliminar tareas.
- Marcar tareas como completadas.
- Organizar tareas por categorías.
- Guardar información mediante LocalStorage.

### 8. Mejoras realizadas

- Interfaz traducida al español.
- Integración de inteligencia artificial local.
- Diseño visual oscuro y moderno.
- Adaptación a diferentes tamaños de pantalla.
- Indicadores de carga y manejo de errores.
- Publicación mediante Nginx.

### 9. Dificultades y soluciones

Durante el desarrollo se presentó un problema de validación de certificados SSL al descargar dependencias desde npm.

También fue necesario configurar Ollama para aceptar conexiones desde otros equipos de la red del laboratorio, ya que inicialmente solo aceptaba conexiones locales.

Se modificó la configuración del servicio, se autorizó el origen de la aplicación y se actualizó la dirección utilizada por el chat.

Finalmente, se comprobó el funcionamiento desde otra computadora de la red.

### 10. Relación con el ODS 8

Este proyecto se relaciona con el Objetivo de Desarrollo Sostenible 8: Trabajo decente y crecimiento económico.

El uso de herramientas de desarrollo web e inteligencia artificial local fortalece las habilidades tecnológicas, fomenta el aprendizaje práctico y permite explorar soluciones digitales que pueden contribuir a la productividad y al desarrollo de nuevas oportunidades laborales.

### 11. Autor

Proyecto académico de Diseño Web II.

Desarrollado con Vue 3 y Ollama.