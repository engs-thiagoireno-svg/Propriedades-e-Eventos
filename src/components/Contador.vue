<script setup>
import { ref } from 'vue'

const emit = defineEmits(['limiteAtingido'])

const contador = ref(0)
const valorLimite = 5

const incrementar = () => {
  contador.value++
  
  if (contador.value === valorLimite) {
    emit('limiteAtingido', contador.value)
  }
}
</script>

<template>
  <div class="atividade-box">
    <h3>Contador do Baguio</h3>
    <p>Valor atual: <strong>{{ contador }}</strong></p>
    <button @click="incrementar">Incrementar</button>
    <p v-if="contador >= valorLimite" class="alerta">
      Alvo de {{ valorLimite }} atingido! O pai já foi notificado.
    </p>
  </div>
</template>

<style scoped>
.atividade-box {
  border: 1px solid #35495e;
  padding: 15px;
  margin-bottom: 20px;
  border-radius: 8px;
}
button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}
.alerta {
  color: #ff6b6b;
  font-size: 0.9em;
  margin-top: 5px;
}
</style>