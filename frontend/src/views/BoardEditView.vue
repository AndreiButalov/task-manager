
<template>
  <div class="mx-auto w-full max-w-4xl space-y-8 px-4 py-8 sm:px-6 lg:py-12 animate-fade-up">

    <!-- Header -->
    <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
      <div>
        <p class="mb-2 text-sm font-medium text-violet-400">
          BOARD EINSTELLUNGEN
        </p>
        <h1 class="text-3xl font-bold tracking-tight text-white sm:text-4xl">
          Board bearbeiten
        </h1>
        <p class="mt-2 text-sm text-gray-400">
          Verwalte den Namen und die Mitglieder deines Boards.
        </p>
      </div>

      <button
        @click="router.push(`/boards/${boardId}`)"
        class="inline-flex items-center justify-center gap-2 rounded-xl border border-white/10 bg-white/5 px-4 py-2.5 text-sm font-medium text-gray-300 transition hover:border-violet-400/40 hover:bg-violet-500/10 hover:text-white"
      >
        <span>←</span>
        Zurück zum Board
      </button>
    </div>

    <!-- Error / Success -->
    <div
      v-if="error"
      class="rounded-xl border border-violet-400/20 bg-violet-500/10 px-4 py-3 text-sm text-violet-200"
    >
      {{ error }}
    </div>

    <!-- Board Name -->
    <section class="rounded-2xl border border-white/10 bg-gray-900/70 p-6 shadow-xl shadow-black/10 backdrop-blur-xl sm:p-8">
      <div class="mb-6 flex items-center gap-3">
        <div class="flex h-11 w-11 items-center justify-center rounded-xl bg-violet-500/15 text-xl text-violet-300">
          ✎
        </div>
        <div>
          <h2 class="text-lg font-semibold text-white">Board-Name</h2>
          <p class="text-sm text-gray-400">Ändere den Namen deines Boards.</p>
        </div>
      </div>

      <form @submit.prevent="saveTitle" class="space-y-4">
        <label for="board-title" class="block text-sm font-medium text-gray-300">
          Neuer Board-Name
        </label>

        <div class="flex flex-col gap-3 sm:flex-row">
          <input
            id="board-title"
            v-model="title"
            type="text"
            placeholder="Board-Namen eingeben..."
            class="min-w-0 flex-1 rounded-xl border border-white/10 bg-gray-950/70 px-4 py-3 text-white outline-none transition placeholder:text-gray-600 focus:border-violet-500 focus:ring-4 focus:ring-violet-500/10"
          />

          <button
            type="submit"
            :disabled="!title.trim()"
            class="rounded-xl bg-violet-600 px-6 py-3 font-semibold text-white shadow-lg shadow-violet-600/20 transition hover:-translate-y-0.5 hover:bg-violet-500 disabled:cursor-not-allowed disabled:opacity-40 disabled:hover:translate-y-0"
          >
            Speichern
          </button>
        </div>
      </form>
    </section>

    <!-- Members -->
    <section class="rounded-2xl border border-white/10 bg-gray-900/70 p-6 shadow-xl shadow-black/10 backdrop-blur-xl sm:p-8">
      <div class="mb-6 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <div class="flex items-center gap-3">
          <div class="flex h-11 w-11 items-center justify-center rounded-xl bg-blue-500/15 text-xl text-blue-300">
            ♙
          </div>
          <div>
            <h2 class="text-lg font-semibold text-white">Mitglieder</h2>
            <p class="text-sm text-gray-400">
              Personen mit Zugriff auf dieses Board.
            </p>
          </div>
        </div>

        <span class="w-fit rounded-full border border-white/10 bg-white/5 px-3 py-1 text-xs font-medium text-gray-300">
          {{ members.length }} Mitglieder
        </span>
      </div>

      <!-- Member List -->
      <div v-if="sortedMembers.length" class="space-y-3">
        <div
          v-for="member in sortedMembers"
          :key="member.id"
          class="group flex flex-col gap-3 rounded-xl border border-white/5 bg-gray-950/50 p-4 transition duration-200 hover:border-violet-400/20 hover:bg-gray-800/60 sm:flex-row sm:items-center sm:justify-between"
        >
          <div class="flex min-w-0 items-center gap-3">
            <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-gradient-to-br from-violet-500 to-indigo-600 text-sm font-bold text-white">
              {{ member.email?.charAt(0).toUpperCase() || '?' }}
            </div>

            <div class="min-w-0">
              <p class="truncate text-sm font-medium text-white">
                {{ member.email }}
              </p>

              <span
                v-if="member.id === board?.owner?.id"
                class="mt-1 inline-flex rounded-full border border-violet-400/20 bg-violet-500/10 px-2 py-0.5 text-xs font-medium text-violet-300"
              >
                Board-Eigentümer
              </span>

              <span
                v-else
                class="mt-1 inline-flex text-xs text-gray-500"
              >
                Mitglied
              </span>
            </div>
          </div>

          <button
            v-if="member.id !== board?.owner?.id"
            @click="removeMember(member.id)"
            class="rounded-lg border border-red-500/20 px-4 py-2 text-sm font-medium text-red-400 transition hover:border-red-500/40 hover:bg-red-500/10 hover:text-red-300"
          >
            Entfernen
          </button>
        </div>
      </div>

      <div v-else class="rounded-xl border border-dashed border-white/10 py-8 text-center text-sm text-gray-500">
        Keine Mitglieder gefunden.
      </div>

      <!-- Add Member -->
      <div class="mt-7 border-t border-white/10 pt-6">
        <h3 class="mb-2 font-semibold text-white">
          Mitglied hinzufügen
        </h3>
        <p class="mb-4 text-sm text-gray-400">
          Lade weitere Personen zu deinem Board ein.
        </p>

        <div v-if="availableMembers.length" class="flex flex-col gap-3 sm:flex-row">
          <select
            v-model="memberSelection"
            class="min-w-0 flex-1 rounded-xl border border-white/10 bg-gray-950 px-4 py-3 text-sm text-white outline-none transition focus:border-violet-500 focus:ring-4 focus:ring-violet-500/10"
          >
            <option
              v-for="member in availableMembers"
              :key="member.id"
              :value="member.id"
              class="bg-gray-900"
            >
              {{ member.email }}
            </option>
          </select>

          <button
            @click="addMember"
            :disabled="!memberSelection"
            class="rounded-xl bg-white/10 px-5 py-3 text-sm font-semibold text-white transition hover:bg-violet-600 disabled:cursor-not-allowed disabled:opacity-40"
          >
            + Mitglied hinzufügen
          </button>
        </div>

        <p v-else class="rounded-xl bg-gray-950/50 p-4 text-sm text-gray-500">
          Es sind momentan keine weiteren Benutzer verfügbar.
        </p>
      </div>
    </section>

    <!-- Danger Zone -->
    <section class="rounded-2xl border border-red-500/20 bg-red-500/[0.04] p-6 sm:p-8">
      <div class="flex flex-col gap-5 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <div class="mb-2 flex items-center gap-2">
            <span class="text-lg text-red-400">⚠</span>
            <h2 class="font-semibold text-red-300">Gefahrenzone</h2>
          </div>
          <p class="max-w-lg text-sm leading-relaxed text-gray-400">
            Wenn du dieses Board löschst, kann es nicht wiederhergestellt werden.
          </p>
        </div>

        <button
          @click="confirmDeleteBoard"
          class="shrink-0 rounded-xl border border-red-500/30 bg-red-500/10 px-5 py-3 text-sm font-semibold text-red-400 transition hover:border-red-500/60 hover:bg-red-500/20 hover:text-red-300"
        >
          Board löschen
        </button>
      </div>
    </section>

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

    <!-- Delete Error Modal -->
    <Teleport to="body">
      <div
        v-if="showBoardErrorModal"
        class="fixed inset-0 z-[10000] flex items-center justify-center bg-black/75 p-4 backdrop-blur-sm"
      >
        <div class="w-full max-w-sm rounded-2xl border border-white/10 bg-gray-900 p-7 shadow-2xl">
          <h3 class="text-lg font-bold text-white">Fehler</h3>
          <p class="mt-3 text-sm text-gray-400">{{ boardErrorMessage }}</p>

          <button
            @click="showBoardErrorModal = false"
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
import { ref, onMounted, computed } from "vue"
import { useRoute, useRouter } from "vue-router"
import api from "../services/api"
import {
  loadBoardMembers,
  loadAvailableMembers,
  addBoardMember,
  removeBoardMember
} from "../services/boardService"

const route = useRoute()
const router = useRouter()
const boardId = route.params.id

const board = ref(null)
const title = ref("")
const members = ref([])
const availableMembers = ref([])
const memberSelection = ref(null)
const error = ref("")
const showDeleteBoardModal = ref(false)
const showBoardErrorModal = ref(false)
const boardErrorMessage = ref("")

async function loadBoard() {
  const res = await api.get(`/boards/${boardId}`)
  board.value = res.data
  title.value = board.value.title
}

async function loadMembers() {
  members.value = await loadBoardMembers(boardId)
  availableMembers.value = await loadAvailableMembers(boardId)
  memberSelection.value = availableMembers.value?.[0]?.id || null
}

async function saveTitle() {
  if (!title.value.trim()) return

  try {
    await api.put(`/boards/${boardId}`, {
      title: title.value.trim()
    })

    error.value = "Änderungen erfolgreich gespeichert."
  } catch (err) {
    console.error(err)
    error.value = "Der Board-Name konnte nicht gespeichert werden."
  }
}

async function deleteBoard() {
  try {
    await api.delete(`/boards/${boardId}`)
    router.push("/boards")
  } catch (err) {
    console.error(err)
    showDeleteBoardModal.value = false
    boardErrorMessage.value = "Board konnte nicht gelöscht werden."
    showBoardErrorModal.value = true
  }
}

async function addMember() {
  if (!memberSelection.value) return

  try {
    await addBoardMember(boardId, memberSelection.value)
    await loadMembers()
  } catch (err) {
    console.error(err)
    error.value = "Mitglied konnte nicht hinzugefügt werden."
  }
}

async function removeMember(userId) {
  if (!confirm("Mitglied wirklich entfernen?")) return

  try {
    await removeBoardMember(boardId, userId)
    await loadMembers()
  } catch (err) {
    console.error(err)
    error.value = "Mitglied konnte nicht entfernt werden."
  }
}

const sortedMembers = computed(() => {
  if (!board.value) return members.value

  return [...members.value].sort((a, b) => {
    if (a.id === board.value.owner?.id) return -1
    if (b.id === board.value.owner?.id) return 1
    return 0
  })
})

function confirmDeleteBoard() {
  showDeleteBoardModal.value = true
}

onMounted(async () => {
  try {
    await loadBoard()
    await loadMembers()
  } catch (err) {
    console.error("Fehler beim Laden der Board-Einstellungen:", err)
    error.value = "Die Board-Einstellungen konnten nicht geladen werden."
  }
})
</script>
