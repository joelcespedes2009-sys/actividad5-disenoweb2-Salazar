<script setup>
import { ref, onMounted, computed, watch, nextTick } from "vue";

const todos = ref([]);
const name = ref("");
const input_content = ref("");
const input_category = ref(null);
const theme = ref("dark");
const filter = ref("all");

const total = computed(() => todos.value.length);
const completed = computed(() =>
  todos.value.filter(t => t.done).length
);
const pending = computed(() =>
  total.value - completed.value
);
const progress = computed(() =>
  total.value
    ? Math.round(completed.value / total.value * 100)
    : 0
);

const todos_asc = computed(() => {
  let items = [...todos.value];

  if (filter.value === "pending") {
    items = items.filter(t => !t.done);
  }

  if (filter.value === "completed") {
    items = items.filter(t => t.done);
  }

  return items.sort((a, b) => a.createdAt - b.createdAt);
});

const toggleTheme = () => {
  theme.value = theme.value === "dark" ? "light" : "dark";
};

watch(theme, (value) => {
  document.documentElement.dataset.theme = value;
  localStorage.setItem("taskflow-theme", value);
});

watch(name, (value) => {
  localStorage.setItem("name", value);
});

watch(todos, (value) => {
  localStorage.setItem("todos", JSON.stringify(value));
}, { deep: true });

const addTodo = () => {
  if (!input_content.value.trim() || !input_category.value) return;

  todos.value.push({
    content: input_content.value.trim(),
    category: input_category.value,
    done: false,
    editable: false,
    createdAt: Date.now()
  });

  input_content.value = "";
  input_category.value = null;
  filter.value = "all";
};

const removeTodo = (todo) => {
  todos.value = todos.value.filter(t => t !== todo);
};

onMounted(() => {
  name.value = localStorage.getItem("name") || "";

  theme.value = localStorage.getItem("taskflow-theme") === "light"
    ? "light" : "dark";

  document.documentElement.dataset.theme = theme.value;

  try {
    const saved = JSON.parse(localStorage.getItem("todos"));
    todos.value = Array.isArray(saved) ? saved : [];
  } catch {
    todos.value = [];
  }
});

// Integracion de inteligencia artificial con Ollama

const question = ref("");
const messages = ref([]);
const loading = ref(false);
const error = ref("");
const chatBox = ref(null);

const suggestions = [
  "Ayúdame a organizar mis tareas",
  "Dame consejos para estudiar",
  "¿Cómo puedo ser más productivo?",
  "Ayúdame a planificar mi día"
];

const scrollChat = async () => {
  await nextTick();

  if (chatBox.value) {
    chatBox.value.scrollTop = chatBox.value.scrollHeight;
  }
};

watch([messages, loading, error], scrollChat, { deep: true });

const quickQuestion = (text) => {
  if (loading.value) return;
  question.value = text;
  sendMessage();
};

const sendMessage = async () => {
  const text = question.value.trim();

  if (!text || loading.value) return;

  messages.value.push({
    role: "user",
    content: text
  });

  question.value = "";
  loading.value = true;
  error.value = "";

  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 180000);

  try {
    const response = await fetch("/api/chat", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      signal: controller.signal,
      body: JSON.stringify({
        model: "qwen3.5:0.8b",
        messages: [
          {
            role: "system",
            content: "Eres el asistente de productividad de TaskFlow AI. Responde siempre en español, de forma breve, clara y útil."
          },
          ...messages.value.slice(-6)
        ],
        stream: false,
        think: false,
        options: {
          num_ctx: 2048,
          num_predict: 150
        }
      })
    });

    if (!response.ok) {
      throw new Error("Error HTTP " + response.status);
    }

    const data = await response.json();

    if (!data.message?.content) {
      throw new Error("Respuesta vacía");
    }

    messages.value.push({
      role: "assistant",
      content: data.message.content
    });

  } catch (err) {
    error.value = err.name === "AbortError"
      ? "La IA tardó demasiado. Intenta nuevamente."
      : "No se pudo conectar con Ollama. Verifica el servicio e intenta nuevamente.";

    messages.value.pop();
    question.value = text;
  } finally {
    clearTimeout(timeout);
    loading.value = false;
  }
};

const clearChat = () => {
  if (loading.value) return;

  messages.value = [];
  error.value = "";
  question.value = "";
};
</script>

<template>
  <main class="app">

    <header class="topbar">
      <div class="brand">
        <div class="brand-icon">✓</div>
        <div>
          <h1>TaskFlow <span>AI</span></h1>
          <p>Productividad inteligente</p>
        </div>
      </div>

      <button class="theme-toggle" @click="toggleTheme">
        {{ theme === "dark" ? "☀ Modo claro" : "☾ Modo oscuro" }}
      </button>
    </header>

    <section class="greeting">
      <div class="hero-label">✦ TU ESPACIO DE PRODUCTIVIDAD</div>

      <h2 class="title">
        ¡Hola,
        <input
          type="text"
          id="name"
          placeholder="Tu nombre"
          aria-label="Tu nombre"
          v-model="name"
        />
        !
      </h2>

      <p>Organiza tu día, alcanza tus objetivos y potencia tu productividad con inteligencia artificial.</p>

      <div class="hero-tags">
        <span>✦ Inteligencia artificial local</span>
        <span>✓ Gestión de tareas</span>
      </div>
    </section>

    <div class="stats-grid">

      <article class="stat-card total-card">
        <div class="stat-icon">▤</div>
        <span>Tareas totales</span>
        <strong>{{ total }}</strong>
        <small>Todas tus actividades</small>
      </article>

      <article class="stat-card completed-card">
        <div class="stat-icon">✓</div>
        <span>Completadas</span>
        <strong>{{ completed }}</strong>
        <small>Objetivos alcanzados</small>
      </article>

      <article class="stat-card pending-card">
        <div class="stat-icon">◷</div>
        <span>Pendientes</span>
        <strong>{{ pending }}</strong>
        <small>Por realizar</small>
      </article>

    </div>

    <section class="progress-section">
      <div class="progress-header">
        <div>
          <h3>Tu progreso</h3>
          <p>Cada tarea completada cuenta.</p>
        </div>
        <strong>{{ progress }}%</strong>
      </div>

      <div
        class="progress-track"
        role="progressbar"
        aria-label="Progreso de tareas"
        :aria-valuenow="progress"
        aria-valuemin="0"
        aria-valuemax="100"
      >
        <div
          class="progress-fill"
          :style="{ width: progress + '%' }"
        ></div>
      </div>

      <p class="progress-caption">
        {{ completed }} de {{ total }} tareas completadas
      </p>
    </section>

    <div class="dashboard-grid">

      <div class="tasks-column">

        <section class="create-todo">
          <div class="section-heading">
            <span class="section-icon">＋</span>
            <div>
              <h3>Nueva tarea</h3>
              <p>Planifica tu siguiente objetivo.</p>
            </div>
          </div>

          <form id="new-todo-form" @submit.prevent="addTodo">

            <label class="field-label" for="content">
              Nombre de la tarea
            </label>

            <input
              type="text"
              id="content"
              placeholder="Ej. Estudiar Diseño Web II"
              v-model="input_content"
              required
            />

            <h4>Categoría</h4>

            <div class="options">

              <label :class="{ selected: input_category === 'business' }">
                <input
                  type="radio"
                  name="category"
                  value="business"
                  v-model="input_category"
                  required
                />
                <span class="bubble business"></span>
                <div>Trabajo / Estudio</div>
              </label>

              <label :class="{ selected: input_category === 'personal' }">
                <input
                  type="radio"
                  name="category"
                  value="personal"
                  v-model="input_category"
                  required
                />
                <span class="bubble personal"></span>
                <div>Personal</div>
              </label>

            </div>

            <button class="primary-button" type="submit">
              ＋ Agregar tarea
            </button>

          </form>
        </section>

        <section class="todo-list">

          <div class="section-heading">
            <span class="section-icon">☷</span>
            <div>
              <h3>Mis tareas</h3>
              <p>Administra tus actividades.</p>
            </div>
          </div>

          <div class="filters">
            <button
              :class="{ active: filter === 'all' }"
              @click="filter = 'all'"
            >Todas</button>

            <button
              :class="{ active: filter === 'pending' }"
              @click="filter = 'pending'"
            >Pendientes</button>

            <button
              :class="{ active: filter === 'completed' }"
              @click="filter = 'completed'"
            >Completadas</button>
          </div>

          <div v-if="!todos_asc.length" class="empty-state">
            <span>☷</span>
            <p>No hay tareas en esta sección.</p>
            <small>Organiza tus actividades y comienza a avanzar.</small>
          </div>

          <div class="list" id="todo-list">

            <div
              v-for="todo in todos_asc"
              :key="todo.createdAt"
              :class="['todo-item', { done: todo.done }]"
            >

              <label>
                <input
                  type="checkbox"
                  v-model="todo.done"
                  :aria-label="'Completar ' + todo.content"
                />
                <span :class="['bubble', todo.category]"></span>
              </label>

              <div class="todo-content">
                <input
                  type="text"
                  v-model="todo.content"
                  aria-label="Editar tarea"
                />

                <small :class="['category-tag', todo.category]">
                  {{ todo.category === "business" ? "Trabajo / Estudio" : "Personal" }}
                </small>
              </div>

              <button
                class="delete"
                @click="removeTodo(todo)"
                aria-label="Eliminar tarea"
                title="Eliminar tarea"
              >✕</button>

            </div>

          </div>
        </section>

      </div>

      <section class="ai-section">

        <div class="ai-header">
          <div class="ai-avatar">✦</div>
          <div>
            <h3>Asistente inteligente</h3>
            <p>Ollama · Qwen 3.5 - 0.8B</p>
            <span class="ai-status">IA local</span>
          </div>
        </div>

        <div
          class="chat-messages"
          ref="chatBox"
          aria-live="polite"
        >

          <div v-if="!messages.length" class="chat-welcome">
            <div class="welcome-icon">✦</div>
            <h3>¿En qué puedo ayudarte?</h3>
            <p>Soy tu asistente de productividad. Puedo ayudarte a organizar tu día, mejorar tus hábitos de estudio y alcanzar tus objetivos.</p>
          </div>

          <div
            v-for="(message, index) in messages"
            :key="index"
            :class="['chat-message', message.role]"
          >
            <strong>
              {{ message.role === "user" ? "Tú" : "✦ TaskFlow AI" }}
            </strong>
            <p>{{ message.content }}</p>
          </div>

          <div v-if="loading" class="ai-loading">
            <div class="typing-dots">
              <span></span>
              <span></span>
              <span></span>
            </div>
            Generando respuesta...
          </div>

          <p v-if="error" class="ai-error" role="alert">
            {{ error }}
          </p>

        </div>

        <div class="suggestions">
          <p>✦ Sugerencias rápidas</p>

          <button
            v-for="suggestion in suggestions"
            :key="suggestion"
            :disabled="loading"
            @click="quickQuestion(suggestion)"
          >
            {{ suggestion }}
          </button>
        </div>

        <form class="chat-form" @submit.prevent="sendMessage">
          <input
            type="text"
            v-model="question"
            placeholder="Escribe tu consulta..."
            :disabled="loading"
            aria-label="Consulta para la inteligencia artificial"
          />

          <button
            type="submit"
            :disabled="loading || !question.trim()"
          >
            {{ loading ? "..." : "Enviar ➤" }}
          </button>
        </form>

        <button
          class="clear-chat"
          @click="clearChat"
          :disabled="loading"
        >
          Limpiar conversación
        </button>

        <p class="ai-note">
          Las respuestas son generadas por un modelo de IA local.
        </p>

      </section>

    </div>

    <footer class="app-footer">
      <strong>TaskFlow AI</strong>
      <p>Desarrollado por Joel Alexander Salazar Cespedes</p>
      <p>Actividad 5 · Diseño Web II · Vue.js + Ollama + Nginx</p>
    </footer>

  </main>
</template>
