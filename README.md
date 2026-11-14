# DevOps 10-2026

## Descrição

API para gerenciamento de tarefas, com operações para criar, consultar,
concluir e excluir tarefas. A aplicação utiliza PostgreSQL para persistência
dos dados.

## Execução local

1. Instale as dependências:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Inicie o PostgreSQL com Docker:

   ```bash
   docker run -d \
     --name banco \
     -p 5432:5432 \
     -e POSTGRES_DB=devops \
     -e POSTGRES_USER=devops \
     -e POSTGRES_PASSWORD=password \
     postgres
   ```

3. Execute a API:

   ```bash
   DATABASE_USERNAME=devops \
   DATABASE_PASSWORD=password \
   DATABASE_ADDRESS=localhost \
   DATABASE=devops \
   fastapi run app/api.py
   ```

   A API estará disponível em `http://localhost:8000`.

## Tecnologias utilizadas

- Python
- FastAPI
- SQLModel e SQLAlchemy
- PostgreSQL
- Docker
- Pytest
- Pylint
- GitHub Actions