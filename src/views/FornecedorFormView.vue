<script setup>
import { computed, onMounted, ref } from 'vue';
import { RouterLink, useRoute, useRouter } from 'vue-router';

const API_URL = 'http://localhost:3000';
const route = useRoute();
const router = useRouter();

const id = route.params.id;
const editando = computed(() => Boolean(id));

const tiposServico = ['Ração', 'Banho', 'Medicamentos', 'Utensílios', 'Outros'];
const mensagemObrigatorio = 'Ops, campo obrigatório. Por favor, preencha-o!';

const fornecedor = ref({
  nome: '',
  razaoSocial: '',
  documento: '',
  telefone: '',
  tipoServico: '',
});

const erros = ref({});
const salvando = ref(false);
const carregando = ref(false);
const sucesso = ref('');
const erro = ref('');

async function carregarFornecedor() {
  carregando.value = true;

  try {
    const res = await fetch(`${API_URL}/fornecedores/${id}`);

    if (!res.ok) {
      throw new Error('Erro ao buscar fornecedor');
    }

    fornecedor.value = await res.json();
  } catch (error) {
    console.error(error);
    erro.value = 'Não foi possível carregar o fornecedor.';
  } finally {
    carregando.value = false;
  }
}

function validar() {
  const novosErros = {};

  Object.keys(fornecedor.value).forEach((campo) => {
    if (!String(fornecedor.value[campo] ?? '').trim()) {
      novosErros[campo] = mensagemObrigatorio;
    }
  });

  erros.value = novosErros;
  return Object.keys(novosErros).length === 0;
}

async function salvarFornecedor() {
  sucesso.value = '';
  erro.value = '';

  if (!validar()) return;

  salvando.value = true;

  try {
    const url = editando.value
      ? `${API_URL}/fornecedores/${id}`
      : `${API_URL}/fornecedores`;

    const res = await fetch(url, {
      method: editando.value ? 'PUT' : 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(fornecedor.value),
    });

    if (!res.ok) {
      throw new Error('Erro ao salvar fornecedor');
    }

    sucesso.value = editando.value
      ? 'Fornecedor atualizado com sucesso!'
      : 'Fornecedor cadastrado com sucesso!';

    
  } catch (error) {
    console.error(error);
    erro.value = 'Não foi possível salvar o fornecedor.';
    salvando.value = false;
  }
}

onMounted(() => {
  if (editando.value) {
    carregarFornecedor();
  }
});
</script>

<template>
  <div>
    <header class="mb-4">
      <h1 class="h2 fw-bold mb-1">
        {{ editando ? 'Editar Fornecedor' : 'Novo Fornecedor' }}
      </h1>
      <p class="text-body-secondary mb-0">
        {{
          editando
            ? 'Altere os dados do fornecedor.'
            : 'Preencha os dados do fornecedor.'
        }}
      </p>
    </header>

    <div
      v-if="sucesso"
      class="alert alert-success"
    >
      {{ sucesso }}
    </div>

    <div
      v-if="erro"
      class="alert alert-danger"
    >
      {{ erro }}
    </div>

    <p v-if="carregando">Carregando fornecedor...</p>

    <form
      v-else
      novalidate
      @submit.prevent="salvarFornecedor"
    >
      <div class="row g-3 mb-4">
        <div class="col-md-6">
          <label
            for="nome"
            class="form-label fw-semibold small"
            >Nome *</label
          >
          <input
            id="nome"
            v-model.trim="fornecedor.nome"
            type="text"
            class="form-control"
            :class="{ 'is-invalid': erros.nome }"
            placeholder="Ex.: Carlos Silva"
          />
          <div class="invalid-feedback">{{ erros.nome }}</div>
        </div>

        <div class="col-md-6">
          <label
            for="razaoSocial"
            class="form-label fw-semibold small"
            >Razão Social *</label
          >
          <input
            id="razaoSocial"
            v-model.trim="fornecedor.razaoSocial"
            type="text"
            class="form-control"
            :class="{ 'is-invalid': erros.razaoSocial }"
            placeholder="Ex.: Pet Alimentos Ltda."
          />
          <div class="invalid-feedback">{{ erros.razaoSocial }}</div>
        </div>

        <div class="col-md-6">
          <label
            for="documento"
            class="form-label fw-semibold small"
            >CPF ou CNPJ *</label
          >
          <input
            id="documento"
            v-model.trim="fornecedor.documento"
            type="text"
            class="form-control"
            :class="{ 'is-invalid': erros.documento }"
            placeholder="000.000.000-00 ou 00.000.000/0000-00"
          />
          <div class="invalid-feedback">{{ erros.documento }}</div>
        </div>

        <div class="col-md-6">
          <label
            for="telefone"
            class="form-label fw-semibold small"
            >Telefone *</label
          >
          <input
            id="telefone"
            v-model.trim="fornecedor.telefone"
            type="tel"
            class="form-control"
            :class="{ 'is-invalid': erros.telefone }"
            placeholder="(00) 00000-0000"
          />
          <div class="invalid-feedback">{{ erros.telefone }}</div>
        </div>

        <div class="col-md-6">
          <label
            for="tipoServico"
            class="form-label fw-semibold small"
            >Tipo de Serviço *</label
          >
          <select
            id="tipoServico"
            v-model="fornecedor.tipoServico"
            class="form-select"
            :class="{ 'is-invalid': erros.tipoServico }"
          >
            <option value="">Selecione uma opção</option>
            <option
              v-for="tipo in tiposServico"
              :key="tipo"
              :value="tipo"
            >
              {{ tipo }}
            </option>
          </select>
          <div class="invalid-feedback">{{ erros.tipoServico }}</div>
        </div>
      </div>

      <div class="d-flex justify-content-end gap-2">
        <RouterLink
          to="/fornecedores"
          class="btn btn-outline-secondary"
        >
          Cancelar
        </RouterLink>
        <button
          type="submit"
          class="btn btn-primary"
          :disabled="salvando"
        >
          {{ salvando ? 'Salvando...' : 'Salvar fornecedor' }}
        </button>
      </div>
    </form>
  </div>
</template>