# Visão Geral

- **Disciplina:** DevOps e Integração Contínua (UNINTER)
- **Cenário:** consultoria de adoção da Cultura DevOps para a *software house* fictícia **CodeFactory Solutions**
- **Produto de exemplo:** `KanbanFlow` — site de página única (SPA) para acompanhamento de tarefas em estilo Kanban, com CRUD completo
- **Stack:** HTML + CSS + JavaScript (front) · PHP 8.4 + MariaDB (back) · Apache (servidor) · Docker/Docker Compose (containers) · GitHub Actions (pipeline de CI/CD)

### 0.0 Links
- [README](https://github.com/olwr/kanbanflow-devops/blob/main/README.md)
- [Licença](https://github.com/olwr/kanbanflow-devops/blob/main/LICENSE)
- [Relatório](https://github.com/olwr/kanbanflow-devops/)

### 0.1 O que será construído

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

### 0.2 Estrutura final do repositório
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