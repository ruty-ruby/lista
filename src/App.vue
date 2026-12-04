<script setup>
import { ref, computed } from 'vue'
import ProdutoChild from './components/ProdutoChild.vue'
import { listaProdutos } from './data/produtos'

const produtos = ref(listaProdutos)
const novaTarefa = ref('')
const alterando = ref(-1)
const filtro = ref('')

function salvarEdicao() {
  if (!novaTarefa.value.trim()) return

  if (alterando.value !== -1) {
    produtos.value[alterando.value].desc = novaTarefa.value
    alterando.value = -1
  } else {
    const novoId = produtos.value.length + 1
    produtos.value.push({ id: novoId, desc: novaTarefa.value, status: 'pendente' })
  }
  novaTarefa.value = ''
}

function editarTarefa(id) {
  const item = produtos.value.find((p) => p.id === id)
  if (item) {
    alterando.value = produtos.value.indexOf(item)
    novaTarefa.value = item.desc
  }
}

function excluirTarefa(id) {
  produtos.value = produtos.value.filter((p) => p.id !== id)
}

function alternarStatus(id) {
  const posicao = produtos.value.findIndex((item) => item.id === id)
  if (posicao !== -1) {
    const novoStatus = produtos.value[posicao].status === 'pendente' ? 'concluida' : 'pendente'
    produtos.value[posicao].status = novoStatus
  }
}

function cancelarEdicao() {
  alterando.value = -1
  novaTarefa.value = ''
}

const totalPendentes = computed(() => {
  return produtos.value.filter((item) => item.status === 'pendente').length
})

const totalConcluidas = computed(() => {
  return produtos.value.filter((item) => item.status === 'concluida').length
})

const tarefasFiltradas = computed(() => {
  if (filtro.value.trim().length > 0) {
    return produtos.value.filter((item) =>
      item.desc.toLowerCase().includes(filtro.value.toLowerCase()),
    )
  } else {
    return produtos.value
  }
})
</script>

<template>
  <div class="container">
    <h1>Lista de Tarefa:</h1>

    <div v-show="alterando !== -1">
      <label>Editar Tarefa</label>
      <input type="text" v-model="novaTarefa" placeholder="Digite a nova tarefa" />
      <button @click.prevent="salvarEdicao()">Salvar</button>
      <button @click.prevent="cancelarEdicao">Cancelar</button>
    </div>

    <div v-show="alterando === -1">
      <label>Adicionar Tarefa</label>
      <input type="text" v-model="novaTarefa" placeholder="Digite a nova tarefa" />
      <button @click.prevent="salvarEdicao()">Adicionar Tarefa</button>
    </div>

    <div>
      <ul>
        <ProdutoChild
          v-for="produto in tarefasFiltradas"
          :key="produto.id"
          :desc="produto.desc"
          :status="produto.status"
          :id="produto.id"
          @excluir="excluirTarefa"
          @alternar="alternarStatus"
          @editar="editarTarefa"
        >
        </ProdutoChild>
      </ul>
    </div>

    <input type="text" placeholder="Filtrar Tarefas" v-model="filtro" />

    <div class="contador">
      <p>Pendentes: {{ totalPendentes }}</p>
      <p>Concluídas: {{ totalConcluidas }}</p>
    </div>
  </div>
</template>

<style scoped>
.container {
  width: min(700px, 100%);
  margin: 30px auto;
  padding: 30px;
  background-color: #0b1f3a;
  border: 1px solid #123456;
  border-radius: 6px;
  color: #ffffff;
}

ul {
  width: min(600px, 100%);
  margin: 20px auto;
  padding: 0;
}

label {
  display: block;
  margin-bottom: 6px;
}

.container > div:nth-of-type(1),
.container > div:nth-of-type(2) {
  margin-bottom: 16px;
}

button {
  background-color: #198754;
  border: none;
  color: #ffffff;
  font-size: 14px;
  border-radius: 4px;
  margin: 7px 8px 7px 0;
  padding: 6px 10px;
  cursor: pointer;
}

button:hover {
  background-color: #157347;
}

button:nth-of-type(2) {
  background-color: #dc3545;
}

button:nth-of-type(2):hover {
  background-color: #bb2d3b;
}

h1 {
  color: #74b9ff;
  font-weight: bold;
  padding: 10px 0 20px;
  font-size: 32px;
}

input {
  padding: 7px;
  border-radius: 6px;
  border: 1px solid #74b9ff;
  background-color: #ffffff;
  color: #111111;
  font-size: 14px;
  margin-right: 6px;
}

input::placeholder {
  color: #4a4a4a;
}

p {
  display: flex;
  font-size: 15px;
  color: #74b9ff;
  font-weight: bold;
}

.contador {
  margin-top: 10px;
}
</style>
