Registro dos problemas enfrentados durante o desenvolvimento do KanbanFlow, com sintoma, causa e solução. Consulte esta página antes de abrir uma Issue: é provável que o problema já tenha acontecido.

## Banco de dados

### `ERROR 1064` ao executar o init.sql

**Sintoma:** erro de sintaxe apontando para uma coluna aparentemente válida.

**Causa:** uso de palavra reservada como nome de coluna. No projeto, a coluna de descrição chamava-se `desc`, que é o `DESC` de `ORDER BY`.

**Solução:** renomear a coluna para `description`. Proteger com crases funciona na criação, mas quebra na montagem dinâmica de campos do método `PUT` da API.

**Reservadas que costumam aparecer:** `desc`, `order`, `group`, `key`, `rank`, `read`, `condition`, `interval`.

### `Table 'kanbanflow.tasks' doesn't exist`

**Sintoma:** a tabela não existe, mesmo com o `init.sql` presente e montado corretamente.

**Causa:** o entrypoint do MariaDB só executa os scripts de `/docker-entrypoint-initdb.d/` quando o diretório de dados está vazio. Se o volume já existia, o script é ignorado — silenciosamente, com apenas uma linha discreta no log.

**Solução:**

```bash
docker compose down -v     # o -v é essencial: remove o volume db_data
docker compose up -d
docker compose logs -f db  # aguarde "ready for connections"
```

**Diagnóstico:** `docker compose logs db | grep -i "already"` revela se a inicialização foi pulada.

### `Can't connect to local server through socket`

**Causa:** o cliente `mariadb` foi executado no container `kanban_app`. O cliente existe nos dois containers, mas o servidor está apenas em `kanban_db`.

**Solução:** use `kanban_db` no `docker exec`.

### O cliente exibe o help em vez de executar a consulta

**Causa:** espaço entre `-p` e a senha. Com espaço, o cliente entende que deve pedir a senha interativamente e trata o argumento seguinte como nome do banco.

**Solução:** senha colada ao parâmetro, ou — preferível — use as variáveis já disponíveis dentro do container:

```bash
docker exec -it kanban_db sh -c \
  'mariadb -u "$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE" -e "SELECT id, title, status FROM tasks;"'
```

### Variável de ambiente vazia no terminal do host

**Causa:** o `.env` é lido pelo Docker Compose, não pelo shell. `$DB_ROOT_PASSWORD` não existe fora dos containers.

**Solução:** `set -a && source .env && set +a`, ou execute o comando de dentro do container.

## Containers

### Porta já em uso

**Sintoma:** `port is already allocated` ao subir o ambiente.

**Causa:** outro serviço ocupa a porta no host — no ambiente de desenvolvimento deste projeto, um Apache instalado localmente.

**Solução:** alterar `APP_PORT` no `.env`. O Apache do container escuta na porta 81 internamente (definida em `docker/apache/ports.conf`), mapeada para 8080 no host.

### `could not find driver`

**Causa:** extensão `pdo_mysql` ausente na imagem.

**Solução:** confirmar `docker-php-ext-install pdo pdo_mysql` no `Dockerfile` e refazer o build. Verificação: `docker exec kanban_app php -m | grep pdo_mysql`.

### Alterações no código não aparecem

O diretório `./src` é montado por bind mount, então mudanças são refletidas sem rebuild. Se não aparecerem, é cache do navegador: `Ctrl+Shift+R`.

## GitHub Actions

### `GitHub Actions is not permitted to create or approve pull requests`

**Causa:** por padrão o `GITHUB_TOKEN` não pode abrir Pull Requests — proteção contra workflows que criem e aprovem as próprias alterações.

**Solução:** Settings → Actions → General → marcar **Allow GitHub Actions to create and approve pull requests**, e reexecutar o job. Alternativa: usar um Personal Access Token guardado como secret.

### `Review required` bloqueando o merge

**Causa:** o ruleset da `main` exige uma aprovação, e o GitHub não permite que o autor aprove o próprio Pull Request.

**Decisão da equipe:** a regra não é afrouxada. Cada release é revisada pelo integrante que não a abriu.

### Pipeline muito lenta na primeira execução

**Causa:** sem cache, o runner compila as extensões do PHP a partir do código-fonte, o que levou cerca de uma hora na primeira execução.

**Situação:** execuções seguintes caem para pouco mais de um minuto. Melhoria pendente: adicionar cache de camadas do Docker ao workflow.

### Aviso de depreciação do Node.js 20

Não afeta o funcionamento. Registrado como dívida técnica: atualizar as actions para versões que executem em Node.js 24.

## Checagem rápida do ambiente

```bash
docker compose ps                                  # ambos devem estar healthy
docker exec kanban_app php -v                      # PHP 8.4.x
docker exec kanban_app php -m | grep pdo_mysql     # extensão carregada
curl -fsS http://localhost:8080/api/health.php     # status ok + versões
```
