<script setup>
import { ref } from 'vue'
//les cases
const board = ref(["", "", "", "", "", "", "", "", ""])
//le joueur qui commence le jeu
const currentPlayer = ref("X")

// const winner = ref(null)
// && !winner.value

function play(index) {
  // Si la case est vide et qu'il n'y a pas encore de gagnant
  if (!board.value[index]) {
    board.value[index] = currentPlayer.value
    // Changer de joueur
    if (currentPlayer.value === "X") {
      currentPlayer.value = "O"
    } else {
      currentPlayer.value = "X"
    }

  }
}


</script>

<template>
  <!-- Etat du jeu -->
  <div class="bg-[#0A0D42]">
    <div
      class="bg-[#1b1e5e] h-[160px] text-white font-serif  text-center rounded-md shadow-md flex flex-col justify-center">
      <h1 class="text-[30px] font-extrabold">État du jeu</h1>
      <p class="text-[20px] leading-15">C'est le tour du Joueur X</p>
    </div>
    <!-- Grille du jeu -->
    <div class="mt-6 flex justify-center ">
      <div class="mt-6 flex justify-center">
        <div class="grid grid-cols-3 gap-2 bg-gray-800 p-4 rounded-lg shadow-lg">
          <div v-for="(cell, index) in board" :key="index" @click="play(index)"
            class="w-[100px] h-[100px] bg-gray-900 hover:bg-gray-700 text-white text-4xl flex items-center justify-center cursor-pointer rounded-lg">
            {{ cell }}
          </div>
        </div>
      </div>
    </div>
    <!-- Boutons -->
    <div class="mt-6 flex justify-center gap-4">
      <button class="bg-blue-600 hover:bg-blue-200 px-4 py-2 rounded-md text-white font-semibold">Rejouer</button>
      <button class="bg-black hover:bg-gray-800 px-4 py-2 rounded-md text-white font-semibold">Déconnexion</button>
    </div>
    <!-- Score -->
    <div class="mt-6 bg-gray-800 w-[500px] mx-auto rounded-lg shadow-md text-white p-4">
      <h2 class="text-lg font-bold mb-2">Tableau des Scores</h2>
      <div class="flex justify-between px-4">
        <p>Victoires Joueur X : <span class="text-blue-400 font-bold">0</span></p>
        <p>Victoires Ordinateur O : <span class="text-red-400 font-bold">0</span></p>
      </div>
      <p class="text-center mt-2">Matchs Nuls : <span class="text-gray-300 font-bold">0</span></p>
    </div>
  </div>
</template>

<style scoped></style>
