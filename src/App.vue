<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'
import Contador from './components/Contador.vue'

const nomeUsuario = ref('Aluno Campo Real')
const reagirAoLimite = (valor) => {
  nomeUsuario.value = `Super Contador de Elite (Atingiu ${valor}!)`
  
  alert(`O componente pai recebeu o aviso! O contador chegou a ${valor}. Mudando o nome da saudação...`)
}
</script>

<template>
  <main class="container">
    <h1>Propriedades e Eventos</h1>
    
    <div class="controle-nome">
      <label>Altere o nome da Prop: </label>
      <input v-model="nomeUsuario" type="text" />
    </div>

    <Saudacao :nome="nomeUsuario" />

    <Contador @limiteAtingido="reagirAoLimite" />
    
    <div class="explicacao">
      <p><strong>Atividade 3 (Integração):</strong> Ao clicar no botão do <code>Contador</code> até chegar a 5, ele vai disparar um evento (<code>emit</code>). O <code>App.vue</code> vai ouvir esse sinal e alterar a propriedade que alimenta o componente <code>Saudacao</code> automaticamente!</p>
    </div>
  </main>
</template>

<style>
.container {
  font-family: Arial, sans-serif;
  max-width: 600px;
  margin: 30px auto;
  padding: 0 20px;
  color: #2c3e50;
}
h1 {
  text-align: center;
  color: #42b883;
}
.controle-nome {
  margin-bottom: 20px;
  background-color: #f8f9fa;
  padding: 10px;
  border-radius: 6px;
}
input {
  padding: 6px;
  border: 1px solid #ccc;
  border-radius: 4px;
  width: 60%;
}
.explicacao {
  background-color: #eef9f2;
  padding: 12px;
  border-left: 4px solid #42b883;
  font-size: 0.9em;
  line-height: 1.4;
}
</style>