<p align="center">
  <img src="https://cdn.simpleicons.org/sequelize/8B5CF6" width="96" alt="Sequelize Template">
</p>

<h1 align="center">Sequelize Template</h1>

<p align="center">

![linguagem](https://img.shields.io/badge/linguagem-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![stack](https://img.shields.io/badge/stack-Node.js-339933?logo=nodedotjs&logoColor=white)
![stack](https://img.shields.io/badge/stack-Express-000000?logo=express&logoColor=white)
![stack](https://img.shields.io/badge/stack-Sequelize-52B0E7?logo=sequelize&logoColor=white)
![stack](https://img.shields.io/badge/stack-MySQL-4479A1?logo=mysql&logoColor=white)
![status](https://img.shields.io/badge/status-template-0969DA)

</p>

> Template para APIs em Node.js com Express, Sequelize e MySQL, pronto para rodar com Docker.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| API | Node.js, Express 4 |
| ORM | Sequelize 6, sequelize-cli |
| Banco de dados | MySQL 8 |
| Ambiente | Docker, Docker Compose, dotenv |

## Requisitos

- Docker e Docker Compose
- Node.js 18 ou superior (para rodar fora do Docker)

## Como executar

```bash
git clone https://github.com/antonioclp/sequelize-nodejs-template.git
cd sequelize-nodejs-template
cp .env.example .env
docker compose up --build -d
docker exec -it api sh
npm run db:reset
```

A API fica disponível em `http://localhost:3001`. Para parar e remover os volumes:

```bash
docker compose down -v
```

## Scripts

| Script | Descrição |
| --- | --- |
| `npm run dev` | Inicia a API em modo de desenvolvimento |
| `npm run db:create` | Cria o banco |
| `npm run db:migrate` | Executa as migrations |
| `npm run db:seed:all` | Popula o banco |
| `npm run db:reset` | Recria o banco do zero |

## Autoria

Desenvolvido por **Antonio Santana**.

[LinkedIn](https://www.linkedin.com/in/antoniosgn/) · [GitHub](https://github.com/antonioclp)
