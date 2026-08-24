## Ambiente

```sh
docker compose up -d --build      # sobe tudo
docker compose ps                 # estado dos containers
docker compose logs -f app        # logs do Apache/PHP
docker compose down -v            # derruba e apaga o volume do banco
docker exec -it kanban_app bash   # shell dentro do container da aplicação
docker exec -it kanban_db sh -c 'mariadb -u "$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"'
```

## Git
```sh
git checkout -b feature/x
git switch -c feature/x dev   # nova branch a partir de dev
git log --oneline --graph --all    # grafo de branches
git shortlog -sn --all             # commits por autor
gh pr create --base dev --title "título da pr" --body "corpo/desc da pr"   # abre pr
```

## API
```sh
# Saúde
curl -s http://localhost:8080/api/health.php

# Listar
curl -s http://localhost:8080/api/tasks.php

# Criar
curl -s -X POST http://localhost:8080/api/tasks.php \
  -H "Content-Type: application/json" \
  -d '{"title":"Configurar backup do MariaDB","description":"Dump diario","priority":"alta","assignee":"Infra"}'

# Atualizar (mover de coluna)
curl -s -X PUT "http://localhost:8080/api/tasks.php?id=1" \
  -H "Content-Type: application/json" \
  -d '{"status":"doing"}'

# Erro de validação (422) — mostra que há tratamento de entrada
curl -s -X POST http://localhost:8080/api/tasks.php \
  -H "Content-Type: application/json" -d '{"title":""}'

# Excluir
curl -s -X DELETE "http://localhost:8080/api/tasks.php?id=5"
```