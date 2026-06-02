<script setup>
defineProps({
  nome: {
    type: String,
    required: true
  }
})
</script>

<template>
  <div class="atividade-box">
    <h3>Salve !</h3>
    <p> Dae <strong>{{ nome }}</strong>! Satisfação em ter você aqui </p>
  </div>
</template>

<style scoped>
.atividade-box {
  border: 1px solid #42b883;
  padding: 15px;
  margin-bottom: 20px;
  border-radius: 8px;
}
</style>