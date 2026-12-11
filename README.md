# ProjetoPessoal

![ProjetoPessoal — Full stack web prototype](docs/portfolio-banner.svg)

![Node.js](https://img.shields.io/badge/Node.js-276039?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-242437?style=flat-square&logo=express&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-584908?style=flat-square&logo=javascript&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-2D527C?style=flat-square&logo=mysql&logoColor=white) ![Academic prototype](https://img.shields.io/badge/Academic%20prototype-553E83?style=flat-square) [![License: MIT](https://img.shields.io/badge/License%3A%20MIT-35604A?style=flat-square)](LICENSE)

An academic full-stack web prototype with Portuguese-language character and story pages, account registration, sign-in and a dashboard.

## Architecture

```mermaid
flowchart TD
    Browser[HTML CSS and JavaScript pages] --> Express[Express routes]
    Express --> Controllers[Controllers]
    Controllers --> Models[Data models]
    Models --> DB[SQL database]
```

The front end lives in [site/public](site/public). [site/app.js](site/app.js) serves static pages and mounts the Express routers. The [Web Data Viz starter attribution](site/package.json) is in the package metadata.

## Run locally

Install Node.js and npm. To exercise the database-backed flows, prepare a local database with [the SQL setup script](site/src/database/script-tabelas.sql) and review [the connection configuration](site/src/database/config.js).

```bash
git clone https://github.com/jhCarneiro/ProjetoPessoal.git
cd ProjetoPessoal/site
npm install
npm start
```

Open the address printed by the server. The application uses `http://localhost:3333` in development mode and `http://localhost:8080` otherwise. To check that Express is serving the web pages, fetch the static landing page using the active port.

```bash
curl --fail --silent --output /dev/null http://localhost:3333/index.html
```

Browse the character pages from the landing page, then try registration and sign-in with local test data after setting up the database.

## HTTP routes

| Method and path | Purpose |
| --- | --- |
| `GET /` | Open the landing page |
| `POST /usuarios/cadastrar` | Register an account |
| `POST /usuarios/autenticar` | Sign in |
| `POST /usuarios/cadastrarResposta` | Submit a response |

**Status:** Academic prototype for local demonstration.
