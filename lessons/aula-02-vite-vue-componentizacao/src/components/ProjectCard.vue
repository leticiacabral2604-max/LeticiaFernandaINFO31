<template>
  <article class="project-card">
    <h2>Problema observado</h2>
    <p>Como tornar as informações mais claras?</p>
    <button type="button">Marcar interesse</button>
  </article>
</template>

<style scoped>
.project-card {
  padding: 24px;
  background: #f4f7f5;
  border-radius: 8px;
}

h2 {
  color: #005c2e;
  margin-top: 0;
}

button {
  background: #005c2e;
  color: white;
  border: 0;
  border-radius: 4px;
  padding: 12px 16px;
  font: inherit;
}

button:focus-visible {
  outline: 3px solid #1f8f3a;
  outline-offset: 3px;
}
</style>
