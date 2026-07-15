# CRUD de Categorias API

API REST desenvolvida com **NestJS** para realizar operações de CRUD (Create, Read, Update e Delete) em categorias.

Este projeto foi criado com o objetivo de praticar conceitos fundamentais do desenvolvimento backend utilizando TypeScript, NestJS, TypeORM e banco de dados MySQL.

---

## Tecnologias utilizadas

* NestJS
* TypeScript
* TypeORM
* MySQL
* Node.js

---

## Funcionalidades

* ✅ Cadastrar categorias
* ✅ Listar todas as categorias
* ✅ Buscar categoria por ID
* ✅ Atualizar categorias
* ✅ Excluir categorias

---

## Estrutura do projeto

```text
src
│
├── categoria
│   ├── controllers
│   ├── entities
│   ├── services
│   └── categoria.module.ts
│
├── app.module.ts
├── app.controller.ts
├── app.service.ts
└── main.ts
```

---

## Como executar o projeto

Clone o repositório:

```bash
git clone https://github.com/lais-codes/projeto_final_bloco_02
```

Entre na pasta do projeto:

```bash
cd projeto_final_bloco_02
```

Instale as dependências:

```bash
npm install
```

Configure a conexão com o banco de dados MySQL no projeto.

Execute em modo de desenvolvimento:

```bash
npm run start:dev
```

---

## Scripts disponíveis

```bash
npm run start
```

Inicia a aplicação.

```bash
npm run start:dev
```

Executa a aplicação em modo desenvolvimento.

```bash
npm run build
```

Compila o projeto.

```bash
npm run start:prod
```

Executa a versão compilada.

```bash
npm run test
```

Executa os testes.

---

## Banco de dados

O projeto utiliza **MySQL** integrado ao **TypeORM** para persistência dos dados.

Entidade implementada:

* Categoria

---

## 📚 Conceitos aplicados

* Arquitetura modular do NestJS
* API REST
* Controllers
* Services
* TypeORM
* Injeção de Dependência
* Operações CRUD
* Persistência de dados com MySQL

---

Este projeto foi desenvolvido para fins de estudo e aprendizado durante a formação em Desenvolvimento Full Stack da Generation Brasil.
