# Instalação ***cmdb_completo***
ir para o diretório do compose completo
```
cd cmdb\Compose\cmdb-completo
```

no arquivo inicia ajusta a senha o usuário do banco para aplicação
```
edit ..\..\Banco\docker\scripts\inicio.sql
```
Edição do arquivo .env que ajusta a senha para conectar no banco de dados
```
edit .env
```

Executa somente o container do banco de dados
```
docker compose -f 'docker-compose.yaml' up -d --build 'db' 
```


copia e executa o arquivo inicial para o banco de dados
```
docker cp ..\..\Banco\docker\scripts\inicio.sql cmdb-completo-db-1:/var/lib/postgresql

docker exec -u postgres cmdb-completo-db-1 bash -c "psql  < /var/lib/postgresql/inicio.sql"
```

Sobe o restante da aplicação
```
docker compose up -d
```