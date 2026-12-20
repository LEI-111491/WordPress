# WordPress: CV de Tomás Leal

Site WordPress com o meu CV, executado com Docker Compose em três contentores: WordPress, MySQL e phpMyAdmin (Ficha 6 de Engenharia de Software, Iscte, 2026/2027).

## Acesso

| Serviço | Endereço | Utilizador | Password |
|---|---|---|---|
| Site (WordPress) | <http://localhost> (porta 80) | | |
| Administração (wp-admin) | <http://localhost/wp-admin> | `tomas` | `^Vljnn$UbwUxTs%WV*` |
| phpMyAdmin | <http://localhost:8081> (porta 8081) | `root` | valor de `MYSQL_ROOT_PASSWORD` no `.env` |

## Estrutura

```
WordPress/
|-- docker-compose.yml   <- os 3 contentores e a rede que os liga
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados wordpress
|-- wp-content/          <- temas, plugins e uploads
`-- README.md
```

## Como executar

1. Criar na raiz um ficheiro `.env` com as passwords da base de dados:
   ```
   MYSQL_ROOT_PASSWORD=...
   MYSQL_USER=...
   MYSQL_PASSWORD=...
   ```
2. Arrancar os contentores:
   ```
   docker compose up -d
   ```
   Na primeira execução, o MySQL importa automaticamente o `db/backup.sql`, que repõe o site com o CV.
3. Abrir <http://localhost>.

## Como foi gerado o backup

```
docker exec wordpress-db-1 mysqldump -uroot -p<MYSQL_ROOT_PASSWORD> --single-transaction --set-gtid-purged=OFF wordpress > db/backup.sql
```
