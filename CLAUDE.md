# CLAUDE.md

Este arquivo fornece orientações ao Claude Code (claude.ai/code) ao trabalhar com o código neste repositório.

## Visão Geral do Projeto

Este é um Backend for Frontend (BFF) educacional construído com FastAPI que faz proxy da [API de Receitas do DummyJSON](https://dummyjson.com/docs/recipes). Ele adiciona autenticação por chave de API sobre a API pública upstream.

## Configuração

Requer Python 3.12+. Após criar e ativar um ambiente virtual:

```bash
pip install -r requirements.txt
```

Crie um arquivo `.env` na raiz do projeto:

```env
API_KEY=SuaChaveSecretaAqui
```

## Executando o servidor

```bash
dotenv run fastapi dev bff/main.py
```

O servidor roda em `http://127.0.0.1:8000`. Documentação interativa disponível em `/docs`.

## Arquitetura

Toda a lógica da aplicação está em `bff/main.py`. Não há banco de dados — cada requisição é encaminhada para `https://dummyjson.com`.

**Fluxo de autenticação:** Toda requisição deve incluir `X-API-Key: <valor>` correspondente à variável de ambiente `API_KEY`. A dependência `get_api_key` aplica essa regra e é injetada via `dependencies=[Depends(get_api_key)]` em cada rota.

**Chamadas upstream:** `dummyjson_get(endpoint, params)` é o único helper assíncrono que encapsula todas as chamadas `httpx` ao DummyJSON, trata erros HTTP e os converte em `HTTPException`s do FastAPI com os códigos de status apropriados.

**Endpoints:**
- `GET /recipes/search?q=<termo>&limit=<n>&skip=<n>` — busca textual paginada
- `GET /recipes/{recipe_id}` — busca uma receita pelo ID (1–50 no DummyJSON)
