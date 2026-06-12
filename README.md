# node_docker_app

Aplicação web simples desenvolvida em Node.js e empacotada em um contêiner Docker.
A aplicação expõe um servidor HTTP na porta 3000 e retorna, na rota raiz (`/`),
um JSON contendo a data e hora local do sistema no campo `timedate`.

## Exemplo de resposta

```json
{
  "timedate": "2025-11-05T10:43:00.000Z"
}
```

---

## Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado

---

## Como construir a imagem Docker

No terminal, dentro da pasta do projeto, execute:

```bash
docker build -t node_docker_app .
```

- `-t node_docker_app` define o nome da imagem
- `.` indica que o Dockerfile está na pasta atual

---

## Como executar o contêiner

```bash
docker run --name meu_app -p 3000:3000 node_docker_app
```

- `--name meu_app` define um nome fixo para o contêiner
- `-p 3000:3000` mapeia a porta 3000 do contêiner para a porta 3000 da máquina

Para rodar em segundo plano (modo detached):

```bash
docker run --name meu_app -d -p 3000:3000 node_docker_app
```

---

## Como testar a aplicação

http://localhost:3000

Com o contêiner em execução, acesse no navegador:

Resposta esperada:

```json
{
  "timedate": "2025-11-05T10:43:00.000Z"
}
```

---

## Como parar e remover o contêiner

```bash
# Parar
docker stop meu_app

# Remover
docker rm meu_app
```

---

## Estrutura do projeto

```
node_docker_app/
├── index.js        # Servidor HTTP Node.js
├── package.json    # Metadados do projeto
├── Dockerfile      # Instruções para construir a imagem Docker
├── .dockerignore   # Arquivos ignorados no build Docker
├── .gitignore      # Arquivos ignorados pelo Git
└── README.md       # Documentação do projeto
```