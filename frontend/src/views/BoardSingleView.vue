
<template>
  <div class="mx-auto w-full max-w-[1600px] px-4 py-8 sm:px-6 lg:px-8">
    <!-- Loading -->
    <div
      v-if="loading"
      class="flex min-h-[50vh] flex-col items-center justify-center gap-4"
    >
      <div class="h-10 w-10 animate-spin rounded-full border-4 border-violet-500/20 border-t-violet-500"></div>
      <p class="text-sm text-slate-400">Board wird geladen...</p>
    </div>
    <!-- Error -->
    <div v-else-if="error" class="rounded-2xl border border-red-500/20 bg-red-500/10 p-6 text-red-300">
      <p class="font-semibold">{{ error }}</p>
      <button
        @click="loadBoardDetail"
        class="mt-4 rounded-xl bg-red-500/20 px-4 py-2 text-sm font-semibold text-red-200 transition hover:bg-red-500/30"
      >
        Erneut versuchen
      </button>
    </div>
    <div v-else-if="board">
      <!-- Header -->
      <header class="mb-10">
        <div class="mb-6 flex flex-wrap items-center justify-between gap-4">
          <button
            @click="$router.push('/boards')"
            class="inline-flex items-center gap-2 text-sm text-slate-400 transition hover:text-white"
          >
            <span class="text-lg">←</span>
            Zurück zu meinen Boards
          </button>

          <span class="rounded-full border border-violet-500/20 bg-violet-500/10 px-4 py-1.5 text-xs font-semibold tracking-wide text-violet-300">
            KANBAN BOARD
          </span>
        </div>

        <div class="flex flex-col justify-between gap-5 sm:flex-row sm:items-end">
          <div>
            <p class="mb-2 text-sm font-medium text-violet-400">
              Projektübersicht
            </p>
            <h1 class="text-3xl font-bold tracking-tight text-white sm:text-4xl">
              {{ board.title }}
            </h1>
            <p class="mt-3 text-sm text-slate-400">
              Erstellt von:
              <span class="text-slate-300">{{ board.owner?.email }}</span>
            </p>
          </div>

          <div class="flex flex-wrap gap-3">
            <div class="rounded-xl border border-white/10 bg-white/[0.03] px-4 py-3">
              <p class="text-xs text-slate-500">Aufgaben insgesamt</p>
              <p class="mt-1 text-xl font-bold text-white">{{ totalTasks }}</p>
            </div>

            <div class="rounded-xl border border-white/10 bg-white/[0.03] px-4 py-3">
              <p class="text-xs text-slate-500">Abgeschlossen</p>
              <p class="mt-1 text-xl font-bold text-emerald-400">{{ completedTasks }}</p>
            </div>
          </div>
        </div>
      </header>
      <!-- Kanban columns -->
      <section>
        <div class="mb-5 flex items-center justify-between">
          <h2 class="text-lg font-semibold text-white">Aufgabenübersicht</h2>
          <p class="text-xs text-slate-500">Aufgaben per Drag & Drop verschieben</p>
        </div>

        <div class="grid grid-cols-3 items-start gap-5">

          <div
            v-for="column in columns"
            :key="column.position"
            @dragover.prevent
            @drop="onDrop(column.position)"
            class="min-h-[450px] rounded-2xl border border-white/[0.08] bg-slate-900/60 p-4 transition-colors hover:border-violet-500/20"
          >

            <!-- Column header -->
            <div class="mb-5 flex items-center justify-between">
              <div class="flex items-center gap-3">
                <span
                  class="h-2.5 w-2.5 rounded-full"
                  :class="{
                    'bg-sky-400': column.position === 0,
                    'bg-amber-400': column.position === 1,
                    'bg-emerald-400': column.position === 2
                  }"
                ></span>

                <h3 class="font-semibold text-white">
                  {{ column.title }}
                </h3>

                <span class="rounded-lg bg-white/[0.06] px-2 py-0.5 text-xs text-slate-400">
                  {{ getList(column.position) ? getTasks(getList(column.position)).length : 0 }}
                </span>
              </div>

              <button
                @click="showTaskForm[column.position] = !showTaskForm[column.position]"
                class="flex h-8 w-8 items-center justify-center rounded-lg border border-white/10 bg-white/[0.04] text-xl text-slate-300 transition hover:border-violet-500/40 hover:bg-violet-500/10 hover:text-violet-300"
                title="Neue Aufgabe"
              >
                +
              </button>
            </div>

            <!-- New task form -->
            <div
              v-if="showTaskForm[column.position]"
              class="mb-4 rounded-xl border border-violet-500/20 bg-violet-500/[0.05] p-4"
            >
              <h4 class="mb-3 text-sm font-semibold text-white">
                Neue Aufgabe erstellen
              </h4>

              <input
                v-model="newTaskTitles[column.position]"
                type="text"
                placeholder="Aufgabentitel"
                class="mb-3 w-full rounded-lg border border-white/10 bg-slate-950/70 px-3 py-2.5 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500"
              />

              <textarea
                v-model="newTaskDescriptions[column.position]"
                placeholder="Beschreibung (optional)"
                rows="3"
                class="w-full resize-y rounded-lg border border-white/10 bg-slate-950/70 px-3 py-2.5 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500"
              ></textarea>

              <p
                v-if="formErrors[column.position]"
                class="mt-2 text-xs text-red-400"
              >
                {{ formErrors[column.position] }}
              </p>

              <div class="mt-3 flex gap-2">
                <button
                  @click="addTask(column.position)"
                  class="flex-1 rounded-lg bg-violet-600 px-3 py-2 text-xs font-semibold text-white transition hover:bg-violet-500"
                >
                  Aufgabe hinzufügen
                </button>

                <button
                  @click="showTaskForm[column.position] = false"
                  class="rounded-lg border border-white/10 px-3 py-2 text-xs text-slate-400 transition hover:bg-white/5 hover:text-white"
                >
                  Abbrechen
                </button>
              </div>
            </div>

            <!-- Tasks -->
            <div v-if="getList(column.position)" class="space-y-3">

              <div
                v-for="task in getTasks(getList(column.position))"
                :key="task.id"
                draggable="true"
                @dragstart="startDragging(task.id)"
                @dragend="currentElement = null"
                class="group cursor-grab rounded-xl border border-white/[0.08] bg-slate-800/70 p-4 transition duration-200 hover:-translate-y-1 hover:border-violet-500/30 hover:bg-slate-800 active:cursor-grabbing"
              >

                <!-- Edit mode -->
                <div v-if="editing[task.id]">
                  <input
                    v-model="editTitles[task.id]"
                    type="text"
                    placeholder="Aufgabentitel"
                    class="mb-3 w-full rounded-lg border border-white/10 bg-slate-950 px-3 py-2 text-sm text-white outline-none focus:border-violet-500"
                  />

                  <textarea
                    v-model="editDescriptions[task.id]"
                    rows="4"
                    placeholder="Beschreibung"
                    class="w-full resize-y rounded-lg border border-white/10 bg-slate-950 px-3 py-2 text-sm text-white outline-none focus:border-violet-500"
                  ></textarea>

                  <div class="mt-3 flex gap-2">
                    <button
                      @click="saveEdit(task)"
                      class="flex-1 rounded-lg bg-violet-600 px-3 py-2 text-xs font-semibold text-white transition hover:bg-violet-500"
                    >
                      Speichern
                    </button>

                    <button
                      @click="cancelEdit(task)"
                      class="rounded-lg border border-white/10 px-3 py-2 text-xs text-slate-400 transition hover:bg-white/5 hover:text-white"
                    >
                      Abbrechen
                    </button>
                  </div>
                </div>

                <!-- Normal mode -->
                <div v-else>
                  <div class="mb-3 flex items-start justify-between gap-3">
                    <h4 class="break-words text-sm font-semibold leading-6 text-white">
                      {{ task.title }}
                    </h4>

                    <span
                      class="shrink-0 rounded-md px-2 py-1 text-[10px] font-semibold"
                      :class="{
                        'bg-sky-500/10 text-sky-300': column.position === 0,
                        'bg-amber-500/10 text-amber-300': column.position === 1,
                        'bg-emerald-500/10 text-emerald-300': column.position === 2
                      }"
                    >
                      {{ column.title }}
                    </span>
                  </div>

                  <p
                    v-if="task.description"
                    class="mb-4 max-h-24 overflow-y-auto whitespace-pre-wrap break-words text-xs leading-5 text-slate-400"
                  >
                    {{ task.description }}
                  </p>

                  <div class="mb-4 space-y-1 border-t border-white/[0.06] pt-3">
                    <p class="text-[11px] text-slate-500">
                      Erstellt: {{ formatDate(task.createdAt) }}
                    </p>

                    <p v-if="task.dueDate" class="text-[11px] text-amber-400">
                      Fällig: {{ formatDate(task.dueDate) }}
                    </p>
                  </div>

                  <div class="flex items-center justify-between gap-2">
                    <span class="text-[10px] text-slate-600">
                      #{{ task.id }}
                    </span>

                    <div class="flex gap-2 opacity-100 transition sm:opacity-70 sm:group-hover:opacity-100">
                      <button
                        @click="startEdit(task)"
                        class="rounded-lg border border-white/10 px-3 py-1.5 text-xs text-slate-300 transition hover:border-violet-500/40 hover:bg-violet-500/10 hover:text-violet-300"
                      >
                        Bearbeiten
                      </button>

                      <button
                        @click="confirmDeleteTask(task.id)"
                        class="rounded-lg border border-white/10 px-3 py-1.5 text-xs text-slate-400 transition hover:border-red-500/30 hover:bg-red-500/10 hover:text-red-400"
                      >
                        Löschen
                      </button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Empty column -->
              <div
                v-if="getTasks(getList(column.position)).length === 0"
                class="flex min-h-32 flex-col items-center justify-center rounded-xl border border-dashed border-white/10 text-center"
              >
                <span class="mb-2 text-2xl text-slate-600">＋</span>
                <p class="text-xs text-slate-500">Noch keine Aufgaben</p>
                <p class="mt-1 text-[11px] text-slate-600">Erstelle deine erste Aufgabe</p>
              </div>
            </div>

            <div
              v-else
              class="rounded-xl border border-dashed border-white/10 p-5 text-center text-xs text-slate-500"
            >
              Diese Spalte ist noch nicht verfügbar.
            </div>
          </div>
        </div>
      </section>
    </div>

    <!-- Delete confirmation modal -->
    <Teleport to="body">
      <div
        v-if="showDeleteModal"
        class="fixed inset-0 z-[100] flex items-center justify-center bg-black/70 p-4 backdrop-blur-sm"
        @click.self="showDeleteModal = false"
      >
        <div class="w-full max-w-md rounded-2xl border border-white/10 bg-slate-900 p-6 shadow-2xl">
          <div class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-red-500/10 text-xl text-red-400">
            !
          </div>

          <h3 class="text-lg font-bold text-white">
            Aufgabe wirklich löschen?
          </h3>

          <p class="mt-2 text-sm leading-6 text-slate-400">
            Diese Aufgabe wird dauerhaft gelöscht. Diese Aktion kann nicht rückgängig gemacht werden.
          </p>

          <div class="mt-6 flex gap-3">
            <button
              @click="showDeleteModal = false"
              class="flex-1 rounded-xl border border-white/10 px-4 py-2.5 text-sm font-medium text-slate-300 transition hover:bg-white/5"
            >
              Abbrechen
            </button>

            <button
              @click="deleteTaskById"
              class="flex-1 rounded-xl bg-red-600 px-4 py-2.5 text-sm font-semibold text-white transition hover:bg-red-500"
            >
              Ja, löschen
            </button>
          </div>
        </div>
      </div>
    </Teleport>

    <!-- Error modal -->
    <Teleport to="body">
      <div
        v-if="showErrorModal"
        class="fixed inset-0 z-[110] flex items-center justify-center bg-black/70 p-4 backdrop-blur-sm"
        @click.self="showErrorModal = false"
      >
        <div class="w-full max-w-sm rounded-2xl border border-white/10 bg-slate-900 p-6 shadow-2xl">
          <h3 class="text-lg font-bold text-white">Fehler</h3>
          <p class="mt-3 text-sm text-slate-400">{{ errorMessage }}</p>

          <button
            @click="showErrorModal = false"
            class="mt-6 w-full rounded-xl bg-violet-600 px-4 py-2.5 text-sm font-semibold text-white transition hover:bg-violet-500"
          >
            Schließen
          </button>
        </div>
      </div>
    </Teleport>

  </div>
</template>

<script setup>
import { computed, ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import {
  loadBoard,
  createTask,
  updateTask,
  deleteTask
} from '../services/boardService'

const route = useRoute()

const board = ref(null)
const error = ref('')
const loading = ref(true)

const boardId = Number(route.params.id)

const columnTitles = ['Todo', 'In Progress', 'Done']

const newTaskTitles = ref({ 0: '', 1: '', 2: '' })
const newTaskDescriptions = ref({ 0: '', 1: '', 2: '' })
const showTaskForm = ref({ 0: false, 1: false, 2: false })

const editing = ref({})
const editTitles = ref({})
const editDescriptions = ref({})

const currentElement = ref(null)
const formErrors = ref({ 0: '', 1: '', 2: '' })

const showDeleteModal = ref(false)
const taskToDelete = ref(null)

const showErrorModal = ref(false)
const errorMessage = ref('')

const columns = computed(() =>
  columnTitles.map((title, index) => ({
    title,
    position: index
  }))
)

const totalTasks = computed(() => {
  return board.value?.taskLists?.reduce(
    (total, list) => total + (list.tasks?.length || 0),
    0
  ) || 0
})

const completedTasks = computed(() => {
  const doneList = board.value?.taskLists?.find(
    list => list.position === 2
  )

  return doneList?.tasks?.length || 0
})

async function loadBoardDetail() {
  try {
    loading.value = true
    error.value = ''

    board.value = await loadBoard(boardId)

    console.log('Geladenes Board:', board.value)
    console.log('Task-Listen:', board.value?.taskLists)
    console.log(
      'Board JSON:',
      JSON.stringify(board.value, null, 2)
    )
  } catch (err) {
    console.error(err)
    error.value =
      err?.response?.data?.error ||
      'Board konnte nicht geladen werden.'
  } finally {
    loading.value = false
  }
}

function getList(position) {
  return board.value?.taskLists?.find(
    list => list.position === position
  ) || null
}

function getTasks(list) {
  return list?.tasks?.slice().sort(
    (a, b) => a.position - b.position
  ) || []
}

async function addTask(position) {
  const list = getList(position)

  if (!list) {
    formErrors.value[position] = 'Diese Spalte wurde nicht gefunden.'
    return
  }

  const title = newTaskTitles.value[position]?.trim()
  const description = newTaskDescriptions.value[position]?.trim()

  formErrors.value[position] = ''

  if (!title) {
    formErrors.value[position] = 'Task-Titel darf nicht leer sein.'
    return
  }

  try {
    await createTask(
      list.id,
      title,
      description,
      getTasks(list).length
    )

    newTaskTitles.value[position] = ''
    newTaskDescriptions.value[position] = ''
    showTaskForm.value[position] = false

    await loadBoardDetail()
  } catch (err) {
    console.error(err)
    formErrors.value[position] =
      err?.response?.data?.error ||
      'Aufgabe konnte nicht erstellt werden.'
  }
}

function startEdit(task) {
  editing.value[task.id] = true
  editTitles.value[task.id] = task.title
  editDescriptions.value[task.id] = task.description || ''
  error.value = ''
}

async function saveEdit(task) {
  const title = editTitles.value[task.id]?.trim()
  const description = editDescriptions.value[task.id] ?? null

  if (!title) {
    error.value = 'Task-Titel darf nicht leer sein.'
    return
  }

  try {
    error.value = ''

    await updateTask(task.id, {
      title,
      description
    })

    editing.value[task.id] = false

    await loadBoardDetail()
  } catch (err) {
    console.error(err)
    error.value = 'Task konnte nicht gespeichert werden.'
  }
}

function cancelEdit(task) {
  editing.value[task.id] = false
}

function confirmDeleteTask(id) {
  taskToDelete.value = id
  showDeleteModal.value = true
}

async function deleteTaskById() {
  try {
    await deleteTask(taskToDelete.value)

    showDeleteModal.value = false
    taskToDelete.value = null

    await loadBoardDetail()
  } catch (err) {
    console.error(err)

    showDeleteModal.value = false
    errorMessage.value = 'Task konnte nicht gelöscht werden.'
    showErrorModal.value = true
  }
}

function formatDate(dateString) {
  if (!dateString) return ''

  const date = new Date(dateString)

  if (isNaN(date.getTime())) return dateString

  return date.toLocaleString('de-DE', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}

function startDragging(taskId) {
  currentElement.value = taskId
}

async function onDrop(targetPosition) {
  const taskId = currentElement.value

  if (!taskId) return

  const targetList = getList(targetPosition)

  if (!targetList) return

  const newPosition = getTasks(targetList).length

  try {
    await updateTask(taskId, {
      task_list_id: targetList.id,
      position: newPosition
    })

    currentElement.value = null

    await loadBoardDetail()
  } catch (err) {
    console.error(err)
    currentElement.value = null
    error.value = 'Task konnte nicht verschoben werden.'
  }
}

onMounted(loadBoardDetail)
</script>
