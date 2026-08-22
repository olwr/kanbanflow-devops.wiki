## O que Será Construído

Uma aplicação de quadro Kanban com três colunas (**A fazer**, **Em andamento**, **Concluído**), onde é possível criar, listar, editar, mover e excluir tarefas (CRUD completo). A aplicação roda em dois containers:
```
┌──────────────────────────────────────────────────────────────┐
│  Host (navegador)  →  http://localhost:8080                  │
└──────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┴─────────────────────┐
        │  container: kanban_app                     │
        │  Debian + Apache 2.4 + PHP 8.4 (mod_php)   │
        │  /var/www/html  →  index.php, assets/, api/ │
        └─────────────────────┬─────────────────────┘
                              │  PDO (rede interna kanban_net)
        ┌─────────────────────┴─────────────────────┐
        │  container: kanban_db                      │
        │  MariaDB 11.4 + volume db_data (persistente)│
        │  init.sql cria schema e dados iniciais      │
        └───────────────────────────────────────────┘
```

## Estrutura Final do Repositório
```
kanbanflow/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── pull_request_template.md
│   └── workflows/
│       ├── ci.yml            # lint + build + testes de fumaça
│       ├── promote.yml       # abre PR automático dev → main
│       └── deploy.yml        # build e "subida" do container ao entrar em main
├── db/
│   └── init.sql
├── docker/
│   ├── apache/000-default.conf
│   └── php/
│       ├── Dockerfile
│       └── php.ini
├── docs/
│   ├── evidencias/           # prints numerados
│   └── arquitetura.md
├── src/
│   ├── api/
│   │   ├── db.php
│   │   ├── health.php
│   │   └── tasks.php
│   ├── assets/
│   │   ├── css/style.css
│   │   └── js/app.js
│   └── index.php
├── .dockerignore
├── .env.example
├── .gitignore
├── CONTRIBUTING.md
├── docker-compose.yml
├── LICENSE
├── README.md
└── VERSION
```

## O que A Automação Faz]
```
 push em feature/*  ──► [CI] lint PHP + validação do compose
                              │
 Pull Request → dev ──► [CI] build da imagem + subida dos containers
                              │        + testes de fumaça na API (CRUD)
                              ▼
 push em dev ─────────► [PROMOTE] abre/atualiza automaticamente
                              │        o Pull Request dev → main
                              ▼
 merge em main ───────────► [DEPLOY] rebuild da imagem, tag com o SHA,
                                     subida do container, verificação de
                                     saúde e publicação da imagem
```