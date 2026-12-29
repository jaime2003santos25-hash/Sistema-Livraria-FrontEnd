# Sistema Livraria — Front-End

![Preview do Sistema Livraria](./src/Screenshots/preview.png)

Interface web do Sistema Livraria, feita em React com Vite e consumindo a API do [Sistema-Livraria-Back-End](https://github.com/jaime2003santos25-hash/Sistema-Livraria-Back-End). Projeto full stack desenvolvido individualmente por [Jayme Santos](https://github.com/jaime2003santos25-hash).

## O problema

Dar uma interface simples e usável para explorar o catálogo de uma livraria — página inicial, livros, categorias e contato — consumindo a API REST em vez de depender só de conteúdo fixo na tela.

## Funcionalidades

- Página inicial com carrossel de livros em destaque
- Catálogo de livros e navegação por categorias
- Página de contato
- Navegação entre páginas com React Router
- Consumo da API com Axios, com a URL configurável por variável de ambiente

## Stack

- React 19
- Vite 8
- React Router DOM
- Axios
- React Icons
- ESLint

## Estrutura

```text
src/
├── Api/         # cliente HTTP (Axios)
├── Assets/      # imagens e capas de livros
├── Components/  # cabeçalho, rodapé e carrossel
├── Data/        # dados locais de apoio
├── Pages/       # Home, Livros, Categoria e Contato
├── Services/    # serviço de livros
├── Utils/       # constantes e utilidades
├── App.jsx
└── main.jsx
```

Documentação do processo de construção nos arquivos `ESTRUTURA_PROJETO.md`, `RELATORIO_FINAL.md`, `CHECKLIST_FINAL.md` e `SUMARIO.md`, na raiz do repositório.

## Como rodar

Pré-requisitos: Node.js e npm. Para o catálogo vir da API, o [back-end](https://github.com/jaime2003santos25-hash/Sistema-Livraria-Back-End) precisa estar rodando localmente.

```bash
npm install
npm run dev
```

A interface fica disponível em `http://localhost:5173`.

Por padrão, a API é buscada em `http://localhost:8080`. Para apontar para outro endereço, defina a variável de ambiente `VITE_API_URL` antes de subir o front-end.

Outros comandos:

```bash
npm run build    # build de produção em dist/
npm run preview  # pré-visualização do build
npm run lint     # verificação com ESLint
```

> Os deploys antigos deste projeto não estão mais no ar. Rode localmente, junto com o back-end, para ver o sistema completo.

## Autor

Projeto desenvolvido individualmente por [Jayme Santos](https://github.com/jaime2003santos25-hash): interface, navegação e integração com a API.

## Aprendizados

Componentização em React, roteamento de SPA, consumo de API com Axios e organização de um projeto front-end em páginas, componentes e serviços.

## Próximos passos

- Melhorar tratamento de erros e estados de carregamento nas telas que consomem a API
- Atualizar as screenshots com o sistema rodando localmente

## Licença

MIT
