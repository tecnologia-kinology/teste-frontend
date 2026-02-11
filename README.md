# 🚀 Frontend Challenge: React.js CRUD

Bem-vindo(a) ao desafio técnico para a vaga de Desenvolvedor(a) Frontend! Este teste tem como objetivo avaliar suas habilidades com React.js, consumo de APIs RESTful e organização de código.

## 📋 O Desafio

Sua missão é construir uma aplicação React que gerencie uma lista de dados consumidos de uma API externa. A aplicação deve ser um CRUD (Create, Read, Update, Delete) funcional.

### Requisitos Obrigatórios

* **Listagem de Itens:** Uma página inicial que busque e exiba uma lista de itens da API.
* **Página de Detalhes:** Ao selecionar um item na lista, o usuário deve ser direcionado para uma rota específica (ex: `/item/:id`) que exiba as informações detalhadas daquele registro.
* **Criação (Create):** Um formulário para adicionar novos itens à lista.
* **Edição (Update):** Funcionalidade para editar as informações de um item existente.
* **Exclusão (Delete):** Botão ou ação para remover um item da listagem.
* **Comunicação HTTP:** Utilizar `fetch` ou `axios` para interagir com a API.

## 🌐 Sugestões de APIs para o Teste

Como o foco é o frontend, você pode utilizar qualquer API pública que suporte operações REST. Abaixo, listamos algumas opções gratuitas que simulam um CRUD:

| API | Descrição | Link |
| :--- | :--- | :--- |
| **JSONPlaceholder** | Posts, Comentários e Usuários | [Acessar](https://jsonplaceholder.typicode.com/) |
| **ReqRes** | Gerenciamento de usuários e login | [Acessar](https://reqres.in/) |
| **Fake Store API** | Produtos de e-commerce e categorias | [Acessar](https://fakestoreapi.com/) |
| **MockAPI** | Permite criar sua própria estrutura CRUD personalizada | [Acessar](https://mockapi.io/) |

> **Nota:** APIs como JSONPlaceholder não salvam os dados permanentemente no servidor. O sucesso das operações de POST, PUT e DELETE é simulado pela API. Certifique-se de refletir essas mudanças na interface do usuário (estado local).

## 🛠️ Critérios de Avaliação

* **Organização:** Estrutura de pastas, separação de componentes e responsabilidades.
* **Gerenciamento de Estado:** Uso eficiente de Hooks (`useState`, `useEffect`) ou Context API.
* **Roteamento:** Implementação correta de rotas (ex: `react-router-dom`).
* **UX/UI:** Tratamento de estados de carregamento (*loading*) e mensagens de erro.
* **Boas Práticas:** Código limpo, legível e consistente.

## 📦 Entrega

1.  Crie um repositório público no seu GitHub.
2.  Desenvolva o projeto na branch `main`.
3.  Atualize este `README.md` com as instruções de como instalar as dependências e rodar o projeto localmente.
4.  Envie o link do repositório para o recrutador responsável.

---
*Boa sorte! Estamos ansiosos para ver sua solução.* 🚀