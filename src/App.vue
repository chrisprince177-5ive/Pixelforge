<template>

  <div class="app">

    <GameHUD
      :score="score"
      :health="health"
      :timer="timer"
    />

    <GameBoard
      :playerX="playerX"
      :hazards="hazards"
    />

    <GameOver
      v-if="isGameOver"
      :score="score"
      @restart="restartGame"
    />

  </div>

</template>

<script setup>

import { ref, onMounted, onUnmounted } from 'vue'

import GameHUD from './components/GameHUD.vue'
import GameBoard from './components/GameBoard.vue'
import GameOver from './components/GameOver.vue'

const score = ref(0)

const health = ref(100)

const timer = ref(0)

const isGameOver = ref(false)

const playerX = ref(250)

const hazards = ref([])

let gameLoop = null

let speed = 1000

function movePlayer(e){

  if(e.key === 'ArrowLeft'){
    playerX.value -= 20
  }

  if(e.key === 'ArrowRight'){
    playerX.value += 20
  }

}

function spawnHazard(){

  hazards.value.push({
    id:Date.now() + Math.random(),
    x:Math.random() * 550,
    y:0
  })

}

function updateHazards(){

  hazards.value.forEach(hazard => {

    hazard.y += 10

    if(
      hazard.y > 420 &&
      hazard.x < playerX.value + 50 &&
      hazard.x + 30 > playerX.value
    ){

      health.value -= 10

    }

  })

}

function startGame(){

  gameLoop = setInterval(() => {

    score.value++

    timer.value++

    spawnHazard()

    updateHazards()

    if(score.value % 10 === 0 && speed > 300){

      clearInterval(gameLoop)

      speed -= 100

      startGame()

    }

    if(health.value <= 0){

      endGame()

    }

  }, speed)

}

function endGame(){

  clearInterval(gameLoop)

  isGameOver.value = true

}

function restartGame(){

  score.value = 0

  health.value = 100

  timer.value = 0

  hazards.value = []

  speed = 1000

  isGameOver.value = false

  startGame()

}

onMounted(() => {

  startGame()

  window.addEventListener('keydown', movePlayer)

})

onUnmounted(() => {

  clearInterval(gameLoop)

  window.removeEventListener('keydown', movePlayer)

})

</script>

<style lang="scss">

$main:#00ffff;

@mixin glow{
  box-shadow:0 0 15px $main;
}

body{
  margin:0;
  background:black;
  font-family:Arial;
}

.app{
  text-align:center;
  color:white;
}

</style>