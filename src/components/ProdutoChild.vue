<script setup>
defineProps(['desc', 'status', 'id', 'item'])
defineEmits(['excluir', 'alternar', 'editar'])
import ButtonChild from './ButtonChild.vue'
</script>

<template>
  <li @click="$emit('alternar', id)" :class="{ concluida: status === 'concluida' }">
    {{ desc }} - ({{ status }})
    <ButtonChild class="excluir" @clique="$emit('excluir', id)"> Excluir </ButtonChild>

    <ButtonChild class="editar" @clique="$emit('editar', id)"> Editar </ButtonChild>
  </li>
</template>

<style scoped>
li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-size: 16px;
  cursor: pointer;
  margin: 6px 0;
  padding: 8px;
  color: #111111;
  background-color: #ffffff;
  border: 1px solid #cccccc;
  border-radius: 4px;
  list-style: none;
}

li:hover {
  background-color: #f3f3f3;
}

li.concluida {
  color: #555555;
  background-color: #eeeeee;
  text-decoration: line-through;
}
</style>
