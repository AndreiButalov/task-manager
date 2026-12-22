
<template>
  <div class="mx-auto w-full max-w-3xl px-4 py-10 sm:px-6">

    <!-- Loading -->
    <div
      v-if="!task"
      class="flex min-h-[40vh] flex-col items-center justify-center gap-4"
    >
      <div class="h-10 w-10 animate-spin rounded-full border-4 border-violet-500/20 border-t-violet-500"></div>

      <p class="text-sm text-slate-400">
        Aufgabe wird geladen...
      </p>
    </div>

    <!-- Task Details -->
    <div
      v-else
      class="overflow-hidden rounded-2xl border border-white/10 bg-slate-900/80 shadow-2xl shadow-black/20"
    >

      <!-- Header -->
      <div class="border-b border-white/[0.08] bg-gradient-to-r from-violet-500/10 to-indigo-500/10 px-6 py-7 sm:px-8">

        <div class="mb-5 flex items-center justify-between">
          <span class="rounded-full border border-violet-500/20 bg-violet-500/10 px-3 py-1.5 text-xs font-semibold tracking-wide text-violet-300">
            TASK DETAILS
          </span>

          <span class="text-xs text-slate-500">
            #{{ task.id }}
          </span>
        </div>

        <h1 class="break-words text-2xl font-bold tracking-tight text-white sm:text-3xl">
          {{ task.title }}
        </h1>

        <p class="mt-3 text-sm text-slate-400">
          Details und Informationen zu dieser Aufgabe.
        </p>
      </div>

      <!-- Description -->
      <div class="p-6 sm:p-8">

        <div class="mb-8">
          <h2 class="mb-3 flex items-center gap-2 text-sm font-semibold text-white">
            <span class="h-2 w-2 rounded-full bg-violet-400"></span>
            Beschreibung
          </h2>

          <div
            v-if="task.description"
            class="rounded-xl border border-white/[0.06] bg-slate-950/50 p-5"
          >
            <p class="whitespace-pre-wrap break-words text-sm leading-7 text-slate-300">
              {{ task.description }}
            </p>
          </div>

          <div
            v-else
            class="rounded-xl border border-dashed border-white/10 p-5"
          >
            <p class="text-sm italic text-slate-500">
              Für diese Aufgabe gibt es keine Beschreibung.
            </p>
          </div>
        </div>

        <!-- Metadata -->
        <div>
          <h2 class="mb-4 text-sm font-semibold text-white">
            Technische Informationen
          </h2>

          <div class="grid grid-cols-1 gap-3 sm:grid-cols-3">

            <div class="rounded-xl border border-white/[0.08] bg-white/[0.03] p-4">
              <p class="text-xs text-slate-500">Task ID</p>
              <p class="mt-2 text-lg font-bold text-white">
                {{ task.id }}
              </p>
            </div>

            <div class="rounded-xl border border-white/[0.08] bg-white/[0.03] p-4">
              <p class="text-xs text-slate-500">Position</p>
              <p class="mt-2 text-lg font-bold text-white">
                {{ task.position }}
              </p>
            </div>

            <div class="rounded-xl border border-white/[0.08] bg-white/[0.03] p-4">
              <p class="text-xs text-slate-500">TaskList ID</p>
              <p class="mt-2 text-lg font-bold text-white">
                {{ task.task_list_id }}
              </p>
            </div>

          </div>
        </div>

      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRoute } from "vue-router";
import api from "@/services/api";

const route = useRoute()
const task = ref(null)

const loadTask = async () => {
  try {
    const res = await api.get("/tasks");

    task.value = res.data.find(
      (t) => t.id === Number(route.params.id)
    );
  } catch (error) {
    console.error("Error loading task:", error);
  }
};

onMounted(loadTask);
</script>
