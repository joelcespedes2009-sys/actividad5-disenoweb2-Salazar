
<script setup>
import { ref, computed, nextTick } from "vue";

const tareas = ref([]);
const nuevaTarea = ref("");
const categoria = ref("personal");

const mensajes = ref([]);
const pregunta = ref("");
const cargando = ref(false);
const error = ref("");
const chat = ref(null);

const modelo = "qwen3.5:0.8b";

const pendientes = computed(() =>
  tareas.value.filter(t => !t.completada).length
);

function agregarTarea() {
  if (!nuevaTarea.value.trim()) return;

  tareas.value.push({
    id: Date.now(),
    texto: nuevaTarea.value.trim(),
    categoria: categoria.value,
    completada: false
  });

  nuevaTarea.value = "";
  guardarTareas();
}

function eliminarTarea(id) {
  tareas.value = tareas.value.filter(t => t.id !== id);
  guardarTareas();
}

function guardarTareas() {
  localStorage.setItem("actividad5-tareas", JSON.stringify(tareas.value));
}

function cargarTareas() {
  try {
    tareas.value = JSON.parse(
      localStorage.getItem("actividad5-tareas") || "[]"
    );
  } catch {
    tareas.value = [];
  }
}

async function desplazarChat() {
  await nextTick();
  if (chat.value) {
    chat.value.scrollTop = chat.value.scrollHeight;
  }
}

async function enviarPregunta() {
  const texto = pregunta.value.trim();

  if (!texto || cargando.value) return;

  error.value = "";
  pregunta.value = "";

  mensajes.value.push({
    role: "user",
    content: texto
  });

  cargando.value = true;
  await desplazarChat();

  try {
    const respuesta = await fetch("http://172.25.4.241:11434/api/chat", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        model: modelo,
        messages: mensajes.value.map(m => ({
          role: m.role,
          content: m.content
        })),
        stream: false,
        think: false
      })
    });

    if (!respuesta.ok) {
      throw new Error(`Ollama respondió con error: ${respuesta.status}`);
    }

    const datos = await respuesta.json();

    if (!datos.message?.content) {
      throw new Error("El modelo no devolvió una respuesta.");
    }

    mensajes.value.push({
      role: "assistant",
      content: datos.message.content
    });

  } catch (e) {
    error.value = "No se pudo conectar con Ollama. Comprueba que esté funcionando en localhost:11434.";
    console.error("Error de Ollama:", e);
  } finally {
    cargando.value = false;
    await desplazarChat();
  }
}

function limpiarChat() {
  if (cargando.value) return;
  mensajes.value = [];
  error.value = "";
}

cargarTareas();
</script>

<template>
  <main class="contenedor">
    <header class="encabezado">
      <div>
        <span class="etiqueta">ACTIVIDAD 5 · DISEÑO WEB II</span>
        <h1>Panel de productividad</h1>
        <p>Organiza tus actividades y consulta tu asistente de inteligencia artificial.</p>
      </div>
      <div class="estado">
        <span class="punto"></span>
        Sistema local
      </div>
    </header>

    <div class="paneles">
      <section class="panel tareas">
        <div class="titulo-panel">
          <div>
            <span class="etiqueta">ORGANIZACIÓN</span>
            <h2>Mis tareas</h2>
          </div>
          <span class="contador">{{ pendientes }} pendientes</span>
        </div>

        <form @submit.prevent="agregarTarea">
          <label for="nueva">Nueva actividad</label>
          <input
            id="nueva"
            v-model="nuevaTarea"
            placeholder="¿Qué necesitas hacer?"
            maxlength="120"
          />

          <label for="categoria">Categoría</label>
          <select id="categoria" v-model="categoria">
            <option value="personal">Personal</option>
            <option value="estudio">Estudios</option>
            <option value="trabajo">Trabajo</option>
          </select>

          <button class="boton principal" type="submit">
            Agregar tarea
          </button>
        </form>

        <div class="lista-tareas">
          <div v-if="tareas.length === 0" class="vacio">
            Todavía no tienes tareas. Agrega tu primera actividad.
          </div>

          <article
            v-for="tarea in tareas"
            :key="tarea.id"
            class="tarea"
            :class="{ terminada: tarea.completada }"
          >
            <input
              type="checkbox"
              v-model="tarea.completada"
              @change="guardarTareas"
              :aria-label="'Completar ' + tarea.texto"
            />

            <div class="datos-tarea">
              <span>{{ tarea.texto }}</span>
              <small>{{ tarea.categoria }}</small>
            </div>

            <button
              class="boton-eliminar"
              @click="eliminarTarea(tarea.id)"
              aria-label="Eliminar tarea"
            >Eliminar</button>
          </article>
        </div>
      </section>

      <section class="panel asistente">
        <div class="titulo-panel">
          <div>
            <span class="etiqueta">INTELIGENCIA ARTIFICIAL</span>
            <h2>Asistente IA</h2>
          </div>
          <span class="modelo">{{ modelo }}</span>
        </div>

        <div class="bienvenida">
          <div class="icono-ia">IA</div>
          <div>
            <strong>Asistente local</strong>
            <p>Pregunta lo que necesites. Las respuestas se generan en tu equipo mediante Ollama.</p>
          </div>
        </div>

        <div class="conversacion" ref="chat">
          <div v-if="mensajes.length === 0" class="vacio">
            Escribe una pregunta para comenzar la conversación.
          </div>

          <div
            v-for="(mensaje, indice) in mensajes"
            :key="indice"
            class="mensaje"
            :class="mensaje.role"
          >
            <span class="autor">
              {{ mensaje.role === "user" ? "Tú" : "Asistente IA" }}
            </span>
            <p>{{ mensaje.content }}</p>
          </div>

          <div v-if="cargando" class="mensaje assistant">
            <span class="autor">Asistente IA</span>
            <p class="escribiendo">Generando respuesta...</p>
          </div>
        </div>

        <p v-if="error" class="error">{{ error }}</p>

        <form class="form-chat" @submit.prevent="enviarPregunta">
          <textarea
            v-model="pregunta"
            placeholder="Escribe tu pregunta..."
            rows="2"
            :disabled="cargando"
            @keydown.enter.exact.prevent="enviarPregunta"
          ></textarea>

          <button
            class="boton principal"
            type="submit"
            :disabled="cargando || !pregunta.trim()"
          >
            {{ cargando ? "Consultando..." : "Enviar pregunta" }}
          </button>
        </form>

        <button
          class="limpiar"
          @click="limpiarChat"
          :disabled="cargando || mensajes.length === 0"
        >
          Limpiar conversación
        </button>
      </section>
    </div>

    <footer>
      Vue 3 · Ollama local · Modelo {{ modelo }}
    </footer>
  </main>
</template>
