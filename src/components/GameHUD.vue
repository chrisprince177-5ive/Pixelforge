<template>
  <div class="hud">

    <h2>Score: {{ score }}</h2>

    <h2>Health: {{ health }}</h2>

    <h2>Time: {{ timer }}</h2>

  </div>
</template>

<script setup>

defineProps({
  score:Number,
  health:Number,
  timer:Number
})

</script>

<style lang="scss">

.hud{
  display:flex;
  justify-content:space-around;
  background:black;
  color:white;
  padding:15px;
}

</style>