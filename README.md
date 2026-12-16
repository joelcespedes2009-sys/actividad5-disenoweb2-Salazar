# TaskFlow AI - Actividad 5

## Datos del estudiante

- Estudiante: Joel Alexander Salazar Cespedes
- Materia: Diseño Web II
- Actividad: Integración de IA local con Ollama en un proyecto Vue
- Docente: Ing. Jared López L
- Gestión: 2026

## 1. Descripción del proyecto base

Se seleccionó la opción A de la actividad: Lista de tareas
desarrollada con Vue 3 y Composition API.

Repositorio original:
https://github.com/mukhlisakhusanboyeva/Todo-List

El proyecto original permite crear, editar, completar y eliminar
tareas, utilizando localStorage para conservar la información.

La aplicación fue modificada y personalizada con el nombre
TaskFlow AI, incorporando un asistente de inteligencia artificial
local orientado a la organización y productividad.

## 2. Tecnologías utilizadas

- Vue 3 y Composition API.
- Vite.
- JavaScript.
- HTML5 y CSS3.
- Node.js 18.20.4.
- npm 9.2.0.
- Ollama 0.40.22.
- Nginx.
- MiniOS Linux.
- Git y GitHub.

## 3. Modelo de inteligencia artificial

Modelo utilizado: qwen3.5:0.8b
Tamaño descargado: 1.3 GB.

Se seleccionó este modelo por su tamaño reducido y su capacidad
para funcionar localmente utilizando los recursos disponibles
en la máquina virtual, sin depender de servicios de IA en la nube.

Comando para descargar el modelo:

```bash
ollama pull qwen3.5:0.8b
```

Comando para probar el modelo:

```bash
ollama run qwen3.5:0.8b
```

## 4. Instalación y ejecución

### 4.1. Clonar el repositorio

```bash
git clone https://github.com/joelcespedes2009-sys/actividad5-disenoweb2-Salazar.git
cd actividad5-disenoweb2-Salazar
```

### 4.2. Instalar Ollama en Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### 4.3. Descargar el modelo

```bash
ollama pull qwen3.5:0.8b
```

### 4.4. Iniciar Ollama

```bash
ollama serve
```

Si Ollama ya está configurado como servicio del sistema,
no es necesario ejecutar nuevamente ollama serve.

Para verificar el servicio:

```bash
systemctl is-active ollama
```

La API local está disponible en:

http://localhost:11434

### 4.5. Instalar las dependencias del proyecto

```bash
npm install
```

### 4.6. Ejecutar el proyecto Vue

```bash
npm run dev
```

Abrir la dirección indicada por Vite en el navegador.
Normalmente:

http://localhost:5173

### 4.7. Generar la versión de producción

```bash
npm run build
```

Los archivos compilados se generan en la carpeta dist.

## 5. Integración de inteligencia artificial

La integración se realizó modificando el componente src/App.vue.

Se incorporó un asistente conversacional que permite enviar
preguntas y recibir respuestas generadas por el modelo local.

La comunicación se realiza mediante fetch, utilizando una
petición HTTP POST al endpoint nativo de Ollama:

/api/chat

El servidor de Vite utiliza un proxy configurado en
vite.config.js que dirige las solicitudes hacia:

http://127.0.0.1:11434

La integración no utiliza servicios externos de inteligencia
artificial ni requiere claves de API.

Se implementaron los siguientes estados y funcionalidades:

- Envío de preguntas al modelo local.
- Visualización de respuestas.
- Indicador de carga durante la generación.
- Manejo de errores de comunicación.
- Control del tiempo de espera.
- Historial de mensajes durante la sesión.
- Botón para limpiar la conversación.
- Preguntas rápidas relacionadas con la productividad.
- Desplazamiento automático de la conversación.

## 6. Modificaciones visuales y experiencia de usuario

Se rediseñó la interfaz original para integrar el asistente
de inteligencia artificial de manera coherente.

Las principales modificaciones fueron:

- Identidad visual personalizada TaskFlow AI.
- Logotipo propio en formato SVG.
- Dashboard de productividad.
- Modo oscuro y modo claro.
- Conservación de la preferencia del tema.
- Diseño adaptable a diferentes tamaños de pantalla.
- Contadores de tareas totales, pendientes y completadas.
- Barra de progreso.
- Filtros de tareas.
- Identificación visual de categorías.
- Interfaz de chat integrada.
- Indicadores visuales de carga y mensajes de error.
- Interfaz en español.

Se conservaron las funcionalidades originales de gestión
de tareas y almacenamiento mediante localStorage.

## 7. Dificultades encontradas y soluciones

### Rendimiento del modelo local

La máquina virtual dispone de recursos limitados.
Se seleccionó un modelo ligero y se configuraron límites
de contexto y generación para reducir el consumo de memoria
y el tiempo de respuesta.

### Comunicación entre Vue y Ollama

Se configuró un proxy en Vite para dirigir las peticiones
de la aplicación hacia la API local de Ollama.

### Publicación mediante Nginx

Se compiló el proyecto y se configuró Nginx para servir
los archivos estáticos y redirigir las solicitudes de IA
hacia Ollama.

Se ajustaron las cabeceras del proxy para solucionar
problemas de acceso a la API.

### Conectividad de la máquina virtual

Se configuró el adaptador de red de VirtualBox en modo
puente para permitir el acceso desde otros equipos
conectados a la misma red local, cuando la red lo permite.

## 8. Publicación adicional mediante Nginx

Como mejora adicional, el proyecto fue publicado utilizando
Nginx en el puerto 8080.

La arquitectura implementada es:

Navegador -> Nginx -> Aplicación Vue
Navegador -> Nginx -> API de Ollama

Nginx y Ollama fueron configurados para iniciarse
automáticamente con el sistema operativo.

Para verificar ambos servicios:

```bash
systemctl is-active nginx ollama
```

Para consultar la dirección IP de la máquina virtual:

```bash
ip -4 addr show eth0
```

Desde otro equipo de la misma red, utilizar:

http://IP-DE-LA-MAQUINA:8080

La dirección IP puede cambiar dependiendo de la red utilizada.

Esta publicación está destinada a demostraciones en una red
local de confianza, no a una exposición pública en Internet.

## 9. Eje transversal

Tecnologías emergentes y adaptabilidad digital.

El desarrollo de TaskFlow AI permitió aplicar conocimientos
de programación web, inteligencia artificial local,
integración de APIs, administración de servicios Linux
y resolución de problemas tecnológicos.

## 10. Relación con el ODS 8

Trabajo decente y crecimiento económico.

TaskFlow AI contribuye al ODS 8 mediante la integración
de inteligencia artificial local como herramienta de apoyo
a la organización de actividades y la productividad.

El uso de Ollama reduce la dependencia de servicios de IA
en la nube y sus costos asociados, facilitando el acceso
a estas tecnologías para estudiantes, trabajadores y pequeños
emprendimientos.

Asimismo, el desarrollo del proyecto fortalece competencias
digitales relacionadas con tecnologías emergentes,
programación web e integración de modelos de lenguaje,
contribuyendo a mejorar las oportunidades de empleabilidad
y crecimiento profesional.

## 11. Repositorio del proyecto

https://github.com/joelcespedes2009-sys/actividad5-disenoweb2-Salazar

## Autor

Joel Alexander Salazar Cespedes

Actividad 5 - Diseño Web II - 2026.
