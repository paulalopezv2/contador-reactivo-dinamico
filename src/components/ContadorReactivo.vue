<script setup>
import { ref, computed } from "vue";

const titulo = ref("Contador Reactivo Dinámico");
const contador = ref(0);

const claseNumero = computed(() => {
  if (contador.value > 0) return "positivo";
  if (contador.value < 0) return "negativo";
  return "neutro";
});

const sumar = () => (contador.value += 1);
const restar = () => (contador.value -= 1);
const multiplicarPor20 = () => (contador.value *= 20);
const dividirPor2 = () => (contador.value = contador.value / 2);
</script>

<template>
  <div class="card">
    <h1>{{ titulo }}</h1>

    <h2 :class="claseNumero">{{ contador }}</h2>

    <!-- Mensaje condicional SOLO cuando vale 0 -->
    <p v-if="contador === 0" class="msg">Estado Neutro</p>

    <div class="botones">
      <!-- modo abreviado: @click -->
      <button @click="sumar">Sumar +1</button>
      <button @click="restar">Restar -1</button>
      <button @click="multiplicarPor20">x 20</button>
      <button @click="dividirPor2">÷ 2</button>
    </div>
  </div>
</template>

<style scoped>
.card {
  max-width: 520px;
  margin: 40px auto;
  padding: 24px;
  text-align: center;
  border: 2px solid #333;
  border-radius: 12px;
  font-family: Arial, Helvetica, sans-serif;
}

.botones {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-top: 16px;
}

button {
  padding: 10px 12px;
  cursor: pointer;
}

.msg {
  margin: 10px 0;
  font-weight: bold;
}

.positivo {
  color: green;
}

.negativo {
  color: red;
}

.neutro {
  color: #333;
}
</style>
