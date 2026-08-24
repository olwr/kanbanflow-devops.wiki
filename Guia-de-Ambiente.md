## Instruções de instalação

Pré-requisitos: Docker Engine 24+ e Docker Compose v2. Nada mais precisa ser
instalado na máquina — nem PHP, nem MariaDB, nem Apache.

```bash
git clone https://github.com/olwr/kanbanflow-devops.git
cd kanbanflow-devops
cp .env.example .env      # ajuste as senhas se desejar
docker compose build
```
O passo `cp .env.example .env` não é opcional: o `.env` está no `.gitignore` e o Compose não sobe sem ele.

## Instruções de execução

```bash
docker compose up -d          # sobe app + banco
docker compose ps             # confere o estado (healthy)
docker compose logs -f app    # acompanha os logs do Apache/PHP
```

Acesse **<http://localhost:8080>**. A API responde em `http://localhost:8080/api/tasks.php`
e a verificação de saúde em `http://localhost:8080/api/health.php`.

Para encerrar:

```bash
docker compose down           # mantém os dados no volume
docker compose down -v        # remove também o volume do banco
```

## Portas

| Onde | Porta | Observação |
| --- | --- | --- |
| Host (navegador) | 8080 | definida por `APP_PORT` no `.env` |
| Apache dentro do container | 81 | definida em `docker/apache/ports.conf` |
| MariaDB | 3306 | apenas na rede interna, sem exposição ao host |

O Apache escuta na 81 internamente para evitar conflito com servidores instalados na máquina do desenvolvedor. Para mudar a porta de acesso, altere apenas `APP_PORT` — não é necessário mexer no `ports.conf`.

## Credenciais padrão de desenvolvimento

Definidas no `.env.example` e injetadas nos containers pelo Compose:

| Variável | Valor de desenvolvimento |
| --- | --- |
| `DB_NAME` | `kanbanflow` |
| `DB_USER` | `kbf_user` |
| `DB_PASSWORD` | `kbf_pass` |
| `DB_HOST` | `db` |

Estas credenciais valem apenas para o ambiente local. Em produção elas vêm de secrets, nunca do repositório.

## Endpoints da API

| Método | Rota | Ação |
| --- | --- | --- |
| GET | /api/tasks.php | Lista todas as tarefas |
| GET | /api/tasks.php?id=1 | Retorna uma tarefa |
| POST | /api/tasks.php | Cria tarefa |
| PUT | /api/tasks.php?id=1 | Atualiza tarefa |
| DELETE | /api/tasks.php?id=1 | Exclui tarefa |

## Problemas comuns

Se algo falhar na primeira execução, o problema quase certamente está nesta lista. Casos menos frequentes estão no [Runbook](https://github.com/olwr/kanbanflow-devops/wiki/Runbook).

### A aplicação não abre no navegador

Verifique se os dois containers estão de pé e saudáveis:

```bash
docker compose ps
```

O `kanban_db` precisa aparecer como `healthy` e o `kanban_app` como `running`. Se o `kanban_app` estiver reiniciando em ciclo, veja o motivo em `docker compose logs app`.

### `port is already allocated`

A porta 8080 está ocupada por outro serviço no host. Altere `APP_PORT` no `.env` para 8081 ou outra livre e suba novamente. Não é preciso rebuildar.

### `Table 'kanbanflow.tasks' doesn't exist`

O volume do banco foi criado antes de o `init.sql` estar no lugar. O MariaDB só executa os scripts de inicialização quando o diretório de dados está vazio, então ele ignorou o script silenciosamente.

```bash
docker compose down -v
docker compose up -d
```

### `Access denied for user`

As credenciais do `.env` foram alteradas depois que o volume já existia. O banco mantém o usuário criado na primeira execução. Recrie o volume com `docker compose down -v`.

### `could not find driver`

A extensão `pdo_mysql` não está na imagem. Confirme com `docker exec kanban_app php -m | grep pdo_mysql` e refaça o build com `docker compose build --no-cache`.

### Alterações no código não aparecem

O diretório `./src` é montado por bind mount, então mudanças em PHP, CSS e JS valem imediatamente, sem rebuild. Se não aparecerem, é cache do navegador: `Ctrl+Shift+R`.

Rebuild só é necessário ao alterar `Dockerfile`, `php.ini`, `000-default.conf` ou `ports.conf`.

### Consultar o banco pelo terminal

Use o container do banco, não o da aplicação, e aproveite as variáveis que o Compose já injeta:

```bash
docker exec -it kanban_db sh -c \
  'mariadb -u "$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE" -e "SELECT id, title, status FROM tasks;"'
```

Atenção: no cliente `mariadb`, a senha vem colada ao `-p`. Com espaço, o cliente pede a senha interativamente e trata o argumento seguinte como nome do banco.

### Começar do zero

Quando nada mais funcionar, o ambiente inteiro é descartável:

```bash
docker compose down -v
docker compose build --no-cache
docker compose up -d
```

O ciclo completo leva pouco mais de um minuto e não deixa resíduo na máquina.
