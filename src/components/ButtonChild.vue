<script setup>
defineProps(['class'])
defineEmits(['clique'])
</script>

<template>
  <button :class="$props.class" @click.prevent="$emit('clique')">
    <slot> </slot>
  </button>
</template>

<style scoped>
button.excluir {
  font-size: 14px;
  background-color: #dc3545;
  color: #ffffff;
  padding: 5px 9px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin: 5px 0 5px 6px;
}

button.excluir:hover {
  background-color: #bb2d3b;
}

button.editar {
  font-size: 14px;
  background-color: #198754;
  color: #ffffff;
  padding: 5px 9px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin: 5px 0 5px 6px;
}

button.editar:hover {
  background-color: #157347;
}
</style>
