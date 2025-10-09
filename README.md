# Enunciado do desafio proposto
Usando Docker:
criar um db com registros
- MySQL
- PostgreSQL
- MongoDB

Crie um banco, tabela, insita um registro e liste

## MySQL
Criando container:
```bash
  docker run -dp 3307:3306 --name desafio_mysql -e MYSQL_ROOT_PASSWORD=vinicius mysql:8.0
```

Acessando container:
```bash
docker exec -it desafio_mysql bash
```

Acessar banco:
```
mysql -u root -p
*insira senha depois
```

Criar database:
```bash
CREATE DATABASE desafio_mysql;
USE desafio_mysql;
```

Criar tabela:
```bash
CREATE TABLE usuario (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100)
);
```

Criar registro
```bash
INSERT INTO usuario (nome) VALUES ('Vinicius');
```

Ler registros:
```bash
SELECT * FROM usuario;
```

## PostgreSQL
Criando container:
```bash
docker run --name desafio_postgresql -e POSTGRES_PASSWORD=vinicius -dp 5433:5432 postgres:15
```

Acessando container:
```bash
docker exec -it desafio_postgresql bash
```

Acessar banco:
```bash
psql -U postgres
```

Criar database:
```bash
CREATE table usuario;
```

Criar tabela:
```bash
CREATE TABLE usuario (
  id SERIAL PRIMARY KEY,
  nome VARCHAR(100)
);
```

Criar registro:
```bash
INSERT INTO usuario (nome) VALUES ('Vinicius');
```

Ler registros:
```bash
SELECT * FROM usuario;
```

## MongoDB
Criando container:
```bash
docker run --name desafio_mongo -dp 27018:27017 mongo:4.4
```

Acessando container:
```bash
docker exec -it desafio_mongo bash
```

Acessar banco:
```bash
mongo
```

Criar database:
```bash
use usuario;
```

Criar coleção:
```bash
db.createCollection("usuario");
```

Criar documento:
```bash
db.produtos.insertOne(
    {
        _id: 1,
        name: "Vinicius"
    }
);
```

Ler documentos:
```bash
db.produtos.find();
```
