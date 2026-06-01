<template>

  <div class="board">

    <div
      class="player"
      :style="{
        left: playerX + 'px'
      }"
    ></div>

    <div
      v-for="hazard in hazards"
      :key="hazard.id"
      class="hazard"
      :style="{
        left: hazard.x + 'px',
        top: hazard.y + 'px'
      }"
    ></div>

  </div>

</template>

<script setup>

defineProps({
  playerX:Number,
  hazards:Array
})

</script>

<style lang="scss">

.board{
  width:600px;
  height:500px;

  background:#222;

  margin:auto;

  position:relative;

  overflow:hidden;
}

.player{
  width:50px;
  height:50px;

  background:cyan;

  position:absolute;

  bottom:20px;
}

.hazard{
  width:30px;
  height:30px;

  background:red;

  position:absolute;
}

</style>