## O que Será Construído

Uma aplicação de quadro Kanban com três colunas (**A fazer**, **Em andamento**, **Concluído**), onde é possível criar, listar, editar, mover e excluir tarefas (CRUD completo). A aplicação roda em dois containers:

```
┌───────────────────────────────────────────────────────────────┐
│  Host (navegador)  →  http://localhost:8080                   │
└───────────────────────────────────────────────────────────────┘
                              │  publicação 8080 → 81
        ┌─────────────────────┴──────────────────────┐
        │  container: kanban_app                      │
        │  Debian + Apache 2.4 (porta 81) + PHP 8.4   │
        │  /var/www/html → index.php, assets/, api/   │
        └─────────────────────┬──────────────────────┘
                              │  PDO (rede interna kanban_net)
        ┌─────────────────────┴──────────────────────┐
        │  container: kanban_db                       │
        │  MariaDB 11.4 + volume db_data (persistente)│
        │  init.sql cria schema e dados iniciais      │
        └────────────────────────────────────────────┘
```

O Apache escuta na porta 81 dentro do container, e não na 80, para evitar conflito com servidores web instalados na máquina do desenvolvedor. O mapeamento para o host é controlado por `APP_PORT` no `.env`. O MariaDB não é exposto ao host: só é alcançável pela rede interna `kanban_net`, o que reduz a superfície de exposição e obriga a aplicação a usar o mesmo caminho que usaria em produção.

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
│   └── init.sql              # schema da tabela tasks e carga inicial
├── docker/
│   ├── apache/
│   │   ├── 000-default.conf  # virtual host da aplicação
│   │   └── ports.conf        # Apache escutando na porta 81
│   └── php/
│       ├── Dockerfile        # imagem php:8.4-apache + pdo_mysql
│       └── php.ini
├── docs/
│   ├── evidencias/           # prints numerados usados no relatório
│   └── arquitetura.md
├── src/
│   ├── api/
│   │   ├── db.php            # conexão PDO a partir das variáveis de ambiente
│   │   ├── health.php        # verificação de saúde (usada pelo Docker e pela CI)
│   │   └── tasks.php         # CRUD REST
│   ├── assets/
│   │   ├── css/style.css
│   │   └── js/app.js
│   └── index.php             # página única do quadro
├── .dockerignore
├── .env.example
├── .gitignore
├── CONTRIBUTING.md
├── docker-compose.yml
├── LICENSE
├── README.md
└── VERSION
```

## O que A Automação Faz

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

A `main` é protegida por um ruleset que exige Pull Request, uma aprovação e a aprovação dos dois checks de CI. Sem isso, a pipeline seria apenas um relatório que se pode ignorar sob pressão de prazo — exatamente o momento em que os erros mais aparecem.
