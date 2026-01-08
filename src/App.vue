<template>
  <div class="container">
    <h1>Cadastro de Membros do NERDS</h1>

    <form @submit.prevent="addMember">
      <input v-model="form.nome" placeholder="Nome" />
      <div class="field">
  <input v-model="form.matricula" placeholder="Matrícula" maxlength="6" @input="handleMatriculaInput" />
  <span v-if="showMatriculaMessage" class="error-message">
    A matrícula só é formada por números
  </span>
  </div>
      <input v-model="form.email" placeholder="E-mail Institucional" />
      <button type="submit">Cadastrar</button>
    </form>

    <input v-model="search" placeholder="Buscar membro..." />

    <table>
      <thead>
        <tr>
          <th>Nome</th>
          <th>Matrícula</th>
          <th>E-mail</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(m, i) in filteredMembers" :key="i">
          <td>{{ m.nome }}</td>
          <td>{{ m.matricula }}</td>
          <td>{{ m.email }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { reactive, ref, computed } from 'vue'

const members = ref([])

const form = reactive({
  nome: '',
  matricula: '',
  email: ''
})

const search = ref('')

/* Controla a exibição da mensagem */
const showMatriculaMessage = ref(false)

function handleMatriculaInput(event) {
  const value = event.target.value

  /* Se tentar digitar letra */
  if (/\D/.test(value)) {
    showMatriculaMessage.value = true
  }

  /* Remove tudo que não for número */
  form.matricula = value.replace(/\D/g, '')

  /* Se existir pelo menos um número, esconde a mensagem */
  if (form.matricula.length > 0) {
    showMatriculaMessage.value = false
  }
}

function addMember() {
  if (!form.nome || !form.matricula || !form.email) {
    alert('Preencha todos os campos obrigatórios')
    return
  }

  if (form.matricula.length !== 6) {
    alert('A matrícula deve conter exatamente 6 números')
    return
  }

  members.value.push({ ...form })

  form.nome = ''
  form.matricula = ''
  form.email = ''
}

const filteredMembers = computed(() =>
  members.value.filter(m =>
    m.nome.toLowerCase().includes(search.value.toLowerCase())
  )
)
</script>

