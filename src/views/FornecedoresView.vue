<script setup>
import { onMounted, ref } from 'vue';
import { RouterLink } from 'vue-router';

const API_URL = 'http://localhost:3000';

const fornecedores = ref([]);
const carregando = ref(true);
const erro = ref('');
const sucesso = ref('');
const fornecedorExcluir = ref(null);

async function carregarFornecedores() {
  try {
    const res = await fetch(`${API_URL}/fornecedores`);

    if (!res.ok) {
      throw new Error('Erro ao carregar os fornecedores');
    }

    fornecedores.value = await res.json();
  } catch (error) {
    console.error(error);
    erro.value = 'Erro ao tentar buscar os dados.';
  } finally {
    carregando.value = false;
  }
}

function abrirModal(fornecedor) {
  fornecedorExcluir.value = fornecedor;
}

function fecharModal() {
  fornecedorExcluir.value = null;
}

async function confirmarExclusao() {
  try {
    const res = await fetch(
      `${API_URL}/fornecedores/${fornecedorExcluir.value.id}`,
      {
        method: 'DELETE',
      },
    );

    if (!res.ok) {
      throw new Error('Erro ao excluir fornecedor');
    }

    fornecedores.value = fornecedores.value.filter(
      (f) => f.id !== fornecedorExcluir.value.id,
    );
    erro.value = '';
    sucesso.value = 'Fornecedor excluído com sucesso!';
  } catch (error) {
    console.error(error);
    sucesso.value = '';
    erro.value = 'Não foi possível excluir o fornecedor.';
  }

  fecharModal();
}

onMounted(carregarFornecedores);
</script>

<template>
  <div>
    <header
      class="d-flex flex-wrap justify-content-between align-items-start gap-3 mb-4"
    >
      <div>
        <h1 class="h2 fw-bold mb-1">Listagem de Fornecedores</h1>
        <p class="text-body-secondary mb-0">
          Empresas e profissionais que atendem o Hotel Pet.
        </p>
      </div>

      <RouterLink
        to="/fornecedores/novo"
        class="btn btn-primary"
      >
        <i
          class="bi bi-plus-lg me-2"
          aria-hidden="true"
        ></i>
        Novo fornecedor
      </RouterLink>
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

    <p v-if="carregando">Carregando fornecedores...</p>

    <div
      v-else-if="!erro || fornecedores.length > 0"
      class="table-responsive"
    >
      <table class="table table-striped table-hover align-middle border">
        <thead class="table-light">
          <tr>
            <th>ID</th>
            <th>Nome</th>
            <th>Razão Social</th>
            <th>CPF/CNPJ</th>
            <th>Telefone</th>
            <th>Tipo de Serviço</th>
            <th>Ações</th>
          </tr>
        </thead>

        <tbody>
          <tr
            v-for="fornecedor in fornecedores"
            :key="fornecedor.id"
          >
            <td>{{ fornecedor.id }}</td>
            <td>{{ fornecedor.nome }}</td>
            <td>{{ fornecedor.razaoSocial }}</td>
            <td>{{ fornecedor.documento }}</td>
            <td>{{ fornecedor.telefone }}</td>
            <td>{{ fornecedor.tipoServico }}</td>
            <td class="text-nowrap">
              <RouterLink
                :to="`/fornecedores/${fornecedor.id}/editar`"
                class="btn btn-outline-primary btn-sm me-2"
              >
                <i
                  class="bi bi-pencil me-1"
                  aria-hidden="true"
                ></i>
                Editar
              </RouterLink>

              <button
                type="button"
                class="btn btn-outline-danger btn-sm"
                @click="abrirModal(fornecedor)"
              >
                <i
                  class="bi bi-trash me-1"
                  aria-hidden="true"
                ></i>
                Excluir
              </button>
            </td>
          </tr>

          <tr v-if="fornecedores.length === 0">
            <td
              colspan="7"
              class="text-center text-body-secondary py-4"
            >
              Nenhum fornecedor cadastrado
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <div v-if="fornecedorExcluir">
      <div
        class="modal d-block"
        tabindex="-1"
      >
        <div class="modal-dialog modal-dialog-centered">
          <div class="modal-content">
            <div class="modal-header">
              <h5 class="modal-title fw-bold">Excluir fornecedor</h5>
            </div>

            <div class="modal-body">
              <p class="mb-1">Deseja realmente excluir este fornecedor?</p>
              <p class="fw-semibold mb-1">
                {{ fornecedorExcluir.razaoSocial }}
              </p>
              <p class="text-body-secondary small mb-0">
                Esta ação removerá o registro da API.
              </p>
            </div>

            <div class="modal-footer">
              <button
                type="button"
                class="btn btn-secondary"
                @click="fecharModal"
              >
                Cancelar
              </button>
              <button
                type="button"
                class="btn btn-danger"
                @click="confirmarExclusao"
              >
                Confirmar exclusão
              </button>
            </div>
          </div>
        </div>
      </div>
      <div class="modal-backdrop show"></div>
    </div>
  </div>
</template>