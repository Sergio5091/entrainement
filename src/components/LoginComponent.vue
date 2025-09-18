<script setup>
import { ref, computed } from 'vue'
const users = [{
  id: 1,
  name: "Sergio",
  email: "moi@gmail.com",
  pass: 123456
}]
const mail = ref("")
const pass = ref()
let ids = 5;
let user = ref({})
// function connect() {
//   return user.value = {
//     id: ids++,
//     email: mail.value,
//     pass: pass.value
//   }
// }


const foundUser = computed(() =>
  users.find(u => u.email === mail.value && u.pass === pass.value) || null
)
function connect() {
  if (foundUser.value) {
    console.log("✅ Utilisateur trouvé :", foundUser.value)
  } else {
    console.log("❌ Email ou mot de passe incorrect")
  }
}




// Onglet actif : "login" ou "signup"
const activeTab = ref("login")

</script>

<template>
  <p>{{ user }}</p>
  <div class="flex justify-center items-center h-screen bg-gray-900">
    <div class="bg-[#1E2128] rounded-2xl w-[384px] h-[532px] shadow-sm p-6 flex flex-col">

      <!-- Titre -->
      <h1 class="font-archivo text-2xl text-white font-extrabold text-center mb-2">
        Bienvenue à Tic Tac Toe Royal
      </h1>
      <p class="font-inter text-sm leading-5 text-[#BDC1CA] text-center mb-6">
        Veuillez vous connecter ou créer<br />un compte pour continuer.
      </p>

      <!-- Onglets Connexion / Inscription -->
      <div class="flex justify-center mb-6">
        <button class="px-4 py-2 rounded-l-md font-medium text-sm transition duration-1000 ease-in-out"
          :class="activeTab === 'login' ? 'bg-[#636AE8] text-white' : 'bg-gray-700 text-gray-300'"
          @click="activeTab = 'login'">
          Connexion
        </button>
        <button class="px-4 py-2 rounded-r-md font-medium text-sm transition duration-300 ease-in-out"
          :class="activeTab === 'signup' ? 'bg-[#636AE8] text-white' : 'bg-gray-700 text-gray-300'"
          @click="activeTab = 'signup'">
          Inscription
        </button>
      </div>

      <!-- Formulaire Inscription -->
      <form v-if="activeTab === 'signup'" class="flex flex-col gap-4 mt-4 flex-grow">
        <div>
          <label class="block text-sm text-white mb-1">Adresse e-mail</label>
          <input type="email" placeholder="votre.email@exemple.com"
            class="w-full px-3 py-2 rounded-md bg-black text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-[#636AE8]" />
        </div>

        <div>
          <label class="block text-sm text-white mb-1">Mot de passe</label>
          <input type="password" placeholder="Entrez un mot de passe"
            class="w-full px-3 py-2 rounded-md bg-black text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-[#636AE8]" />
        </div>

        <div>
          <label class="block text-sm text-white mb-1">Confirmer</label>
          <input type="password" placeholder="Confirmer le mot de passe"
            class="w-full px-3 py-2 rounded-md bg-black text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-[#636AE8]" />
        </div>

        <button type="submit"
          class="mt-auto bg-[#636AE8] text-white py-2 rounded-md font-semibold hover:bg-[#4f56d8] transition">
          S'inscrire
        </button>
      </form>

      <!-- Formulaire Connexion -->
      <form v-else class="flex flex-col gap-4 mt-4 flex-grow" @submit.prevent="connect">
        <div>
          <label class="block text-sm text-white mb-1">Adresse e-mail</label>
          <input type="email" placeholder="votre.email@exemple.com"
            class="w-full px-3 py-2 rounded-md bg-black text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-[#636AE8]"
            v-model="mail" />
        </div>

        <div>
          <label class="block text-sm text-white mb-1">Mot de passe</label>
          <input type="password" placeholder="********"
            class="w-full px-3 py-2 rounded-md bg-black text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-[#636AE8]"
            v-model="pass" />
        </div>

        <button type="submit"
          class="mt-auto bg-[#636AE8] text-white py-2 rounded-md font-semibold hover:bg-[#4f56d8] transition">
          Se connecter
        </button>
      </form>

    </div>
  </div>
</template>
