
<template>
  <div class="w-full">

    <!-- Header -->
    <div class="mb-7">
      <div class="mx-auto mb-4 flex h-14 w-14 items-center justify-center rounded-2xl bg-gradient-to-br from-violet-500 to-indigo-600 text-2xl text-white shadow-lg shadow-violet-500/20">
        ⚙
      </div>

      <h1 class="text-center text-2xl font-bold text-white">
        Profil bearbeiten
      </h1>

      <p class="mt-2 text-center text-sm text-slate-400">
        Verwalte deine persönlichen Informationen.
      </p>
    </div>

    <!-- Form -->
    <div class="space-y-5">

      <!-- First name -->
      <div>
        <label class="mb-2 block text-sm font-medium text-slate-300">
          Vorname
        </label>

        <input
          v-model="firstName"
          type="text"
          placeholder="Dein Vorname"
          class="w-full rounded-xl border border-white/10 bg-slate-950/70 px-4 py-3 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500 focus:ring-2 focus:ring-violet-500/20"
        />
      </div>

      <!-- Last name -->
      <div>
        <label class="mb-2 block text-sm font-medium text-slate-300">
          Nachname
        </label>

        <input
          v-model="lastName"
          type="text"
          placeholder="Dein Nachname"
          class="w-full rounded-xl border border-white/10 bg-slate-950/70 px-4 py-3 text-sm text-white outline-none transition placeholder:text-slate-600 focus:border-violet-500 focus:ring-2 focus:ring-violet-500/20"
        />
      </div>

      <!-- Email -->
      <div>
        <label class="mb-2 block text-sm font-medium text-slate-300">
          E-Mail-Adresse
        </label>

        <input
          :value="email"
          type="email"
          disabled
          class="w-full cursor-not-allowed rounded-xl border border-white/[0.06] bg-slate-800/60 px-4 py-3 text-sm text-slate-500 outline-none"
        />

        <p class="mt-2 text-xs text-slate-500">
          Die E-Mail-Adresse kann hier nicht geändert werden.
        </p>
      </div>

    </div>

    <!-- Success message -->
    <div
      v-if="success"
      class="mt-5 rounded-xl border border-emerald-500/20 bg-emerald-500/10 px-4 py-3 text-sm text-emerald-400"
    >
      <span class="mr-2">✓</span>
      {{ success }}
    </div>

    <!-- Footer -->
    <div class="mt-7">
      <button
        @click="saveProfile"
        class="w-full rounded-xl bg-gradient-to-r from-violet-600 to-indigo-600 px-4 py-3 text-sm font-semibold text-white shadow-lg shadow-violet-500/20 transition duration-200 hover:-translate-y-0.5 hover:from-violet-500 hover:to-indigo-500 hover:shadow-violet-500/30 active:translate-y-0"
      >
        Änderungen speichern
        <span class="ml-2">→</span>
      </button>
    </div>

  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import api from "../services/api";
import { loadProfile } from "../services/boardService.js";

const firstName = ref("")
const lastName = ref("")
const email = ref("")
const success = ref("")
const emit = defineEmits(['saved'])

async function load() {
    const profile = await loadProfile();

    firstName.value = profile.firstName;
    lastName.value = profile.lastName;
    email.value = profile.email;
}

async function saveProfile() {
    await api.put("/me", {
        firstName: firstName.value,
        lastName: lastName.value,
    });

    success.value = "Profil gespeichert!";

    emit('saved')
}

onMounted(load);
</script>
