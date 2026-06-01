<template>

  <div class="overlay">

    <h1>GAME OVER</h1>

    <h2>Final Score: {{ score }}</h2>

    <button @click="$emit('restart')">
      Restart
    </button>

  </div>

</template>

<script setup>

defineProps({
  score:Number
})

defineEmits(['restart'])

</script>

<style lang="scss">

.overlay{
  position:absolute;
  top:0;
  left:0;

  width:100%;
  height:100%;

  background:rgba(0,0,0,0.8);

  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;

  color:white;
}

button{
  padding:10px 20px;
  cursor:pointer;
}

</style>