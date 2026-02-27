# Refund API

Este é um serviço RESTful desenvolvido em Node.js com TypeScript que fornece suporte para autenticação de usuários, upload de comprovantes e controle de pedidos de reembolso. O objetivo principal é servir como backend demonstrativo e pode ser integrado a aplicações front-end ou móveis.

## Visão Geral do Projeto

- API construída com **Express** e **TypeScript**.
- **Prisma ORM** para acesso a banco PostgreSQL.
- Autenticação baseada em **JWT** com filtros de autorização.
- **Multer** para tratamento de uploads de arquivos.
- Estrutura modular organizada por responsabilidades (controllers, middlewares, routes etc).

## Estrutura de Pastas

```
prisma/                 # Migrations, schema e configuração do banco
src/
  app.ts                # Configura o express, middlewares e rotas
  server.ts             # Ponto de entrada para iniciar o servidor
  configs/              # Configurações de upload e autenticação
  controllers/          # Lógica das rotas (users, sessions, uploads, refunds)
  database/             # Cliente Prisma
  middlewares/          # Autenticação, autorização, tratamento de erros
  providers/            # Abstração para armazenamento (ex.: disk-storage)
  routes/               # Definição dos endpoints e agrupamento de rotas
  types/                # Declarações de tipos adicionais (ex.: express.d.ts)
  utils/                # Utilitários como AppError
tmp/                    # Pasta usada para armazenar uploads temporários
```

## Funcionalidades

1. **Usuários**
   - Cadastro (`POST /users`).
   - Login (`POST /sessions`) com geração de token JWT.
   - Usuários autenticados recebem token para acessar rotas protegidas.
   - Controle para que cada usuário só acesse seus recursos.

2. **Sessões**
   - Criação de sessão autenticada.
   - Middleware `ensure-authentication` valida o token em requests.

3. **Uploads**
   - Endpoint para envio de arquivos (`POST /uploads`).
   - Armazenamento local em `tmp/uploads` via provider `disk-storage`.
   - Nomeação única dos arquivos para evitar conflitos.
   - Necessita de autenticação.

4. **Reembolsos**
   - Criação de pedido de reembolso com referência ao arquivo enviado.
   - Listagem e manipulação dos rompantes vinculados ao usuário.
   - Proteção para evitar alterações de reembolsos de terceiros.

5. **Validação e Tratamento de Erros**
   - `AppError` para erros customizados.
   - Middleware `error-handling.ts` captura e formata respostas de erro.

## 🛠️ Tecnologias Utilizadas

- **Node.js** 18+ com **TypeScript**
- **Express** 4.x
- **Prisma** 5.x + PostgreSQL
- **JWT** para autenticação
- **Multer** para multipart/form-data
- **ts-node-dev** para desenvolvimento com recarga automática

## Dependências Relevantes

- `@types/express`, `@types/multer` para tipagem
- `prisma` e `@prisma/client`
- `jsonwebtoken`, `bcryptjs` para hash de senha
- `uuid` para gerar identificadores de arquivos

## Configuração e Uso

1. Instale dependências:

   ```bash
   npm install
   ```

2. Ajuste variáveis de ambiente (arquivo `.env` ou export):
   - `DATABASE_URL` (connection string do PostgreSQL)
   - `JWT_SECRET` (segredo para tokens)
   - `PORT` (opcional; default 3333)

3. Execute migrations e gere o cliente Prisma:

   ```bash
   npx prisma migrate dev --name init
   ```

4. Inicie o servidor em modo de desenvolvimento:

   ```bash
   npm run dev
   ```

   O servidor escuta por padrão em `http://localhost:3333`.

## Rotas Principais

| Método                                   | Rota        | Descrição                    | Autenticação |
| ---------------------------------------- | ----------- | ---------------------------- | ------------ |
| POST                                     | `/users`    | Cria um novo usuário         | não          |
| POST                                     | `/sessions` | Gera token de login          | não          |
| POST                                     | `/uploads`  | Envia arquivo                | sim          |
| POST                                     | `/refunds`  | Registra pedido de reembolso | sim          |
| GET                                      | `/refunds`  | Lista reembolsos do usuário  | sim          |
| (demais CRUDs aplicáveis em controllers) |

> Para detalhes de payloads e validações, consulte os controllers em `src/controllers`.

## Notas Adicionais

- A implementação de storage local (`disk-storage`) pode ser substituída por provedores de nuvem (S3, GCP etc).
- Tipos estendidos em `src/types/express.d.ts` adicionam propriedade `user` ao `Request`.
- Objetos de erro padronizados e códigos HTTP apropriados são retornados.
- As migrations residem em `prisma/migrations` e contêm o SQL necessário para a criação das tabelas.

## Scripts Disponíveis

No `package.json`:

- `npm run dev` – inicia `ts-node-dev` em `src/server.ts`.
- `npm run build` – compila TypeScript para `dist` (se configurado).
- `npx prisma ...` – ferramenta CLI de Prisma para migrations e studio.
