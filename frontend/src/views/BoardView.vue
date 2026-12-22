
<template>
  <div class="mx-auto w-full max-w-7xl space-y-9 px-4 py-8 sm:px-6 lg:py-12 animate-fade-up">

    <!-- Header -->
    <div class="flex flex-col gap-5 md:flex-row md:items-end md:justify-between">
      <div>
        <p class="mb-2 text-sm font-semibold tracking-widest text-violet-400">
          DEIN WORKSPACE
        </p>

        <h1 class="text-3xl font-bold tracking-tight text-white sm:text-4xl">
          Meine Boards
        </h1>

        <p class="mt-2 text-sm text-gray-400">
          Organisiere deine Projekte und arbeite gemeinsam mit deinem Team.
        </p>
      </div>

      <div class="flex items-center gap-3 rounded-xl border border-white/10 bg-white/5 px-4 py-3">
        <div class="flex h-9 w-9 items-center justify-center rounded-lg bg-violet-500/15 text-lg text-violet-300">
          ▦
        </div>

        <div>
          <p class="text-xl font-bold text-white">{{ boards.length }}</p>
          <p class="text-xs text-gray-400">Boards insgesamt</p>
        </div>
      </div>
    </div>

    <!-- Create Board -->
    <section class="relative overflow-hidden rounded-2xl border border-violet-400/20 bg-gradient-to-br from-violet-600/15 via-gray-900 to-gray-900 p-6 shadow-xl shadow-black/10 sm:p-8">
      <div class="pointer-events-none absolute -right-20 -top-24 h-64 w-64 rounded-full bg-violet-500/10 blur-3xl"></div>

      <div class="relative">
        <div class="mb-5 flex items-center gap-3">
          <div class="flex h-11 w-11 items-center justify-center rounded-xl bg-violet-500/20 text-2xl text-violet-300">
            +
          </div>

          <div>
            <h2 class="text-lg font-semibold text-white">
              Neues Board erstellen
            </h2>
            <p class="text-sm text-gray-400">
              Starte ein neues Projekt und organisiere deine Aufgaben.
            </p>
          </div>
        </div>

        <form @submit.prevent="createBoard" class="flex flex-col gap-3 sm:flex-row">
          <input
            v-model="newTitle"
            type="text"
            maxlength="100"
            placeholder="Wie soll dein Board heißen?"
            class="min-w-0 flex-1 rounded-xl border border-white/10 bg-gray-950/70 px-4 py-3 text-white outline-none transition placeholder:text-gray-600 focus:border-violet-500 focus:ring-4 focus:ring-violet-500/10"
          />

          <button
            type="submit"
            :disabled="!newTitle.trim()"
            class="inline-flex items-center justify-center gap-2 rounded-xl bg-violet-600 px-6 py-3 font-semibold text-white shadow-lg shadow-violet-600/20 transition hover:-translate-y-0.5 hover:bg-violet-500 disabled:cursor-not-allowed disabled:opacity-40 disabled:hover:translate-y-0"
          >
            <span class="text-lg">+</span>
            Board erstellen
          </button>
        </form>

        <p
          v-if="error"
          class="mt-3 text-sm text-red-400"
        >
          {{ error }}
        </p>
      </div>
    </section>

    <!-- Board List Header -->
    <div class="flex items-center justify-between">
      <div>
        <h2 class="text-xl font-bold text-white">
          Alle Boards
        </h2>
        <p class="mt-1 text-sm text-gray-500">
          Deine Projekte auf einen Blick.
        </p>
      </div>
    </div>

    <!-- Loading -->
    <div
      v-if="loading"
      class="flex flex-col items-center justify-center rounded-2xl border border-white/10 bg-gray-900/50 py-16"
    >
      <div class="h-9 w-9 animate-spin rounded-full border-2 border-violet-500/20 border-t-violet-400"></div>
      <p class="mt-4 text-sm text-gray-400">Boards werden geladen...</p>
    </div>

    <!-- Empty State -->
    <div
      v-else-if="!boards.length"
      class="rounded-2xl border border-dashed border-white/10 bg-gray-900/40 px-6 py-16 text-center"
    >
      <div class="mx-auto mb-5 flex h-16 w-16 items-center justify-center rounded-2xl bg-violet-500/10 text-3xl text-violet-300">
        ▦
      </div>

      <h3 class="text-lg font-semibold text-white">
        Noch keine Boards vorhanden
      </h3>

      <p class="mx-auto mt-2 max-w-sm text-sm leading-relaxed text-gray-400">
        Erstelle dein erstes Board und beginne damit, deine Projekte zu organisieren.
      </p>
    </div>

    <!-- Board Cards -->
    <div v-else class="grid grid-cols-1 gap-5 md:grid-cols-2 xl:grid-cols-3">
      <article
        v-for="(board, index) in boards"
        :key="board.id"
        class="group relative flex min-w-0 flex-col overflow-hidden rounded-2xl border border-white/10 bg-gray-900/70 p-5 shadow-lg shadow-black/10 transition duration-300 hover:-translate-y-1 hover:border-violet-400/30 hover:bg-gray-800/80 hover:shadow-xl hover:shadow-violet-950/20"
        :style="{ animationDelay: `${index * 70}ms` }"
      >
        <!-- Decorative accent -->
        <div class="absolute left-0 top-0 h-1 w-full bg-gradient-to-r from-violet-600 via-indigo-500 to-transparent opacity-70 transition group-hover:opacity-100"></div>

        <!-- Board Header -->
        <div class="flex items-start justify-between gap-3">
          <router-link
            :to="{ name: 'boardSingle', params: { id: board.id } }"
            class="flex min-w-0 flex-1 items-center gap-3"
          >
            <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-gradient-to-br from-violet-500/20 to-indigo-500/20 text-xl text-violet-300 transition group-hover:from-violet-500/30 group-hover:to-indigo-500/30">
              ▦
            </div>

            <div class="min-w-0">
              <h3 class="truncate text-base font-semibold text-white transition group-hover:text-violet-300">
                {{ board.title }}
              </h3>
              <p class="mt-1 text-xs text-gray-500">
                Projekt-Board
              </p>
            </div>
          </router-link>

          <span class="shrink-0 rounded-lg border border-white/10 bg-white/5 px-2.5 py-1 text-xs text-gray-400">
            {{ board.members?.length || 0 }} Personen
          </span>
        </div>

        <!-- Members -->
        <div class="mt-7 border-t border-white/5 pt-5">
          <div class="mb-3 flex items-center justify-between">
            <p class="text-xs font-semibold uppercase tracking-wider text-gray-500">
              Mitglieder
            </p>
            <span class="text-xs text-gray-600">
              {{ board.members?.length || 0 }}
            </span>
          </div>

          <div v-if="board.members?.length" class="flex flex-wrap items-center gap-2">
            <div
              v-for="member in board.members"
              :key="member.id"
              :title="formatMemberName(member)"
              class="flex max-w-full items-center gap-2 rounded-full border border-white/5 bg-gray-950/60 py-1 pl-1 pr-3 transition hover:border-violet-400/30"
            >
              <div class="flex h-7 w-7 shrink-0 items-center justify-center rounded-full bg-gradient-to-br from-violet-500 to-indigo-600 text-xs font-bold text-white">
                {{ formatMemberName(member)?.charAt(0).toUpperCase() || '?' }}
              </div>

              <span class="max-w-32 truncate text-xs text-gray-300">
                {{ formatMemberName(member) }}
              </span>
            </div>
          </div>

          <p v-else class="text-sm text-gray-600">
            Noch keine Mitglieder.
          </p>
        </div>

        <!-- Actions -->
        <div class="mt-auto flex gap-2 border-t border-white/5 pt-5">
          <router-link
            :to="{ name: 'boardSingle', params: { id: board.id } }"
            class="flex-1 rounded-xl bg-violet-600/15 px-3 py-2.5 text-center text-sm font-semibold text-violet-300 transition hover:bg-violet-600 hover:text-white"
          >
            Öffnen →
          </router-link>

          <button
            @click="editBoard(board.id)"
            class="rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 text-sm font-medium text-gray-300 transition hover:border-violet-400/30 hover:bg-violet-500/10 hover:text-white"
            title="Board bearbeiten"
          >
            ✎
          </button>

          <button
            @click="confirmDeleteBoard(board.id)"
            class="rounded-xl border border-red-500/15 bg-red-500/5 px-4 py-2.5 text-sm font-medium text-red-400 transition hover:border-red-500/40 hover:bg-red-500/15 hover:text-red-300"
            title="Board löschen"
          >
            ×
          </button>
        </div>
      </article>
    </div>

    <!-- Delete Modal -->
    <Teleport to="body">
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="showDeleteBoardModal"
          class="fixed inset-0 z-[9999] flex items-center justify-center bg-black/75 p-4 backdrop-blur-sm"
          @click.self="showDeleteBoardModal = false"
        >
          <div class="w-full max-w-md rounded-2xl border border-white/10 bg-gray-900 p-7 shadow-2xl shadow-black/40">
            <div class="mx-auto mb-5 flex h-14 w-14 items-center justify-center rounded-2xl bg-red-500/10 text-2xl text-red-400">
              ⚠
            </div>

            <h3 class="text-center text-xl font-bold text-white">
              Board wirklich löschen?
            </h3>

            <p class="mt-3 text-center text-sm leading-relaxed text-gray-400">
              Möchtest du dieses Board wirklich löschen? Diese Aktion kann nicht rückgängig gemacht werden.
            </p>

            <div class="mt-7 flex flex-col-reverse gap-3 sm:flex-row">
              <button
                @click="showDeleteBoardModal = false"
                class="flex-1 rounded-xl border border-white/10 bg-white/5 px-4 py-3 text-sm font-semibold text-gray-300 transition hover:bg-white/10 hover:text-white"
              >
                Abbrechen
              </button>

              <button
                @click="deleteBoard"
                class="flex-1 rounded-xl bg-red-600 px-4 py-3 text-sm font-semibold text-white transition hover:bg-red-500"
              >
                Ja, löschen
              </button>
            </div>
          </div>
        </div>
      </Transition>
    </Teleport>

    <!-- Error Modal -->
    <Teleport to="body">
      <div
        v-if="showErrorModal"
        class="fixed inset-0 z-[10000] flex items-center justify-center bg-black/75 p-4 backdrop-blur-sm"
      >
        <div class="w-full max-w-sm rounded-2xl border border-white/10 bg-gray-900 p-7 shadow-2xl">
          <h3 class="text-lg font-bold text-white">Fehler</h3>

          <p class="mt-3 text-sm text-gray-400">
            {{ errorMessage }}
          </p>

          <button
            @click="showErrorModal = false"
            class="mt-6 w-full rounded-xl bg-violet-600 px-4 py-3 font-semibold text-white transition hover:bg-violet-500"
          >
            Schließen
          </button>
        </div>
      </div>
    </Teleport>

  </div>
</template>

<script setup>
import { ref, onMounted } from "vue"
import { useRouter } from "vue-router"
import api from "../services/api"
import {
  loadBoards,
  loadBoardMembers,
  loadAvailableMembers,
  formatMemberName
} from "../services/boardService"

const boards = ref([])
const newTitle = ref("")
const error = ref("")
const memberSelection = ref({})
const availableMembers = ref({})
const router = useRouter()

const showDeleteBoardModal = ref(false)
const boardToDelete = ref(null)
const showErrorModal = ref(false)
const errorMessage = ref("")
const loading = ref(true)

async function refreshBoards() {
  try {
    boards.value = await loadBoards()

    await Promise.all(
      boards.value.map(board => loadMembers(board))
    )
  } catch (err) {
    console.error("Fehler beim Laden der Boards:", err)
    error.value = "Boards konnten nicht geladen werden."
  } finally {
    loading.value = false
  }
}

async function createBoard() {
  const title = newTitle.value.trim()

  if (!title) {
    error.value = "Der Titel darf nicht leer sein."
    return
  }

  try {
    error.value = ""

    await api.post("/boards", { title })

    newTitle.value = ""
    await refreshBoards()
  } catch (err) {
    console.error(err)
    error.value = "Board konnte nicht erstellt werden."
  }
}

async function deleteBoard() {
  try {
    await api.delete(`/boards/${boardToDelete.value}`)

    boardToDelete.value = null
    showDeleteBoardModal.value = false

    await refreshBoards()
  } catch (err) {
    console.error(err)
    showDeleteBoardModal.value = false
    errorMessage.value = "Board konnte nicht gelöscht werden."
    showErrorModal.value = true
  }
}

function confirmDeleteBoard(id) {
  boardToDelete.value = id
  showDeleteBoardModal.value = true
}

async function loadMembers(board) {
  board.members = await loadBoardMembers(board.id)

  availableMembers.value[board.id] =
    await loadAvailableMembers(board.id)

  memberSelection.value[board.id] =
    availableMembers.value[board.id]?.[0]?.id || null
}

function editBoard(boardId) {
  router.push({
    name: "boardEdit",
    params: { id: boardId }
  })
}

onMounted(refreshBoards)
</script>
