🏎️ Formula 1 API

API REST inspirada no universo da Fórmula 1, desenvolvida com Node.js, TypeScript e Fastify.

O projeto foi criado com o objetivo de praticar desenvolvimento back-end, criação de APIs, rotas HTTP, manipulação de dados e utilização do TypeScript com Node.js.

🚀 Funcionalidades

A API permite:

🏁 Listar equipes da Fórmula 1
👨‍🚀 Listar pilotos
🔎 Buscar um piloto pelo ID
🌐 Consumir os dados através de rotas HTTP
⚡ Executar uma API utilizando Fastify
🔄 Permitir requisições externas através de CORS
🛠️ Tecnologias utilizadas
Node.js
TypeScript
Fastify
@fastify/cors
TSX
TSUP
📡 Rotas da API
Listar equipes
GET /teams

Retorna as equipes cadastradas na API.

Listar pilotos
GET /drivers

Retorna todos os pilotos cadastrados.

Buscar piloto por ID
GET /drivers/:id

Exemplo:

GET /drivers/1

Caso o piloto não exista, a API retorna:

{
  "message": "Driver Not Found"
}
📂 Estrutura do projeto
Projeto-formula1
└── project-formula-1
    └── node-f1
        ├── src
        │   └── server.ts
        ├── package.json
        ├── package-lock.json
        ├── tsconfig.json
        └── README.MD
▶️ Como executar

Clone o repositório:

git clone https://github.com/s4muellucas/Projeto-formula1.git

Entre na pasta do projeto:

cd Projeto-formula1/project-formula-1/node-f1

Instale as dependências:

npm install

Execute o servidor em modo de desenvolvimento:

npm run start:dev

O servidor será iniciado em:

http://localhost:3333
💡 Objetivo do projeto

Este projeto faz parte dos meus estudos em desenvolvimento back-end e foi desenvolvido para colocar em prática conceitos como:

APIs REST
Rotas HTTP
Node.js
TypeScript
Fastify
Manipulação de dados
Organização de aplicações back-end
