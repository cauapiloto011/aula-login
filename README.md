# Configurar o alembic
Inicie o alembic

no terminal: python -m alembic init migrations

# Edite o arquivo  arquivo alembic.init na linha 89 e deixe assim:
aqlalchemy.url =

# Depois edite o arquivo migrations/env.py


# rodar o alembic - criar uma migrations
python -m alembic revision --autogenerate -m "Criar tabela usuarios"

# Aplique a migration
python -m alembic upgrade head