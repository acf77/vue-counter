<template>
  <div class="container">
    <h1>Counter</h1>
    <p class="count">{{ count }}</p>
    <div class="buttons">
      <button @click="count--">−</button>
      <button @click="count = 0" class="reset">Reset</button>
      <button @click="count++">+</button>
    </div>
    <p class="deployed-on">Deployed on <strong>Trapiche</strong></p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #0f0f0f;
  font-family: system-ui, sans-serif;
  color: #fff;
}

.container {
  text-align: center;
}

h1 {
  font-size: 1.2rem;
  font-weight: 500;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  margin-bottom: 1rem;
}

.count {
  font-size: 8rem;
  font-weight: 700;
  line-height: 1;
  margin-bottom: 2rem;
  font-variant-numeric: tabular-nums;
}

.buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

button {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: 2px solid #333;
  background: #1a1a1a;
  color: #fff;
  font-size: 1.5rem;
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s;
}

button:hover {
  background: #2a2a2a;
  border-color: #555;
}

.reset {
  width: auto;
  border-radius: 28px;
  padding: 0 1.5rem;
  font-size: 0.85rem;
  letter-spacing: 0.05em;
}

.deployed-on {
  margin-top: 3rem;
  font-size: 0.8rem;
  color: #444;
}
</style>
