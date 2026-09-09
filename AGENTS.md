# AGENTS.md

Orientações para rodar este projeto, para pessoas ou agentes.

## Stack

FastAPI, SQLAlchemy 2, Alembic, Pydantic v2. Banco SQLite por padrão, Python 3.10+.

## Setup rápido

Não precisa de `.env`. Os valores padrão de banco e limiares estão em `app/core/config.py`.

```
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Suba a API:

```
uvicorn app.main:app --reload
```

O app cria as tabelas sozinho no primeiro start, via `create_all` em `app/main.py`. Quem preferir o caminho formal de migrations:

```
cp .env.example .env
alembic upgrade head
```

Swagger em http://127.0.0.1:8000/docs.

## Testes

```
pip install -r requirements-dev.txt
pytest tests/ -v
```

Os testes usam um SQLite temporário e não dependem de `.env`.

## Onde fica cada coisa

- Regras de negócio em `app/services/meteorologia_service.py`.
- Rotas em `app/routers/`.
- Configuração de banco e limiares em `app/core/config.py`, lida de variáveis de ambiente quando existem.
- Lista completa de endpoints no `README.md`.

## Firmware

`firmware/` é um projeto PlatformIO para ESP32, com DHT22, LCD e LEDs. Compila com `pio run` dentro de `firmware/`. Não interfere no backend.
