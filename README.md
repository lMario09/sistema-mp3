# Organizador de Metadados MP3

Aplicativo FastAPI base para organizar e gerenciar metadados de arquivos MP3. Este projeto serve como base para futura implementação de funcionalidades de manipulação de tags ID3.

## Estado Atual

O projeto consiste em uma aplicação FastAPI com um endpoint e um schema Pydantic que define o contrato da resposta.

### Estrutura

```text
fast_zero/
├── __init__.py
├── app.py      # instância do FastAPI e definição das rotas
└── schemas.py  # schemas Pydantic (contratos dos dados da API)
tests/
├── __init__.py
└── test_app.py
```

### GET /

Retorna `200 OK` com o corpo no formato do schema `Message`:

```json
{
  "message": "Hello, World!"
}
```

### Schemas

O arquivo `fast_zero/schemas.py` concentra os schemas Pydantic usados pela API.

**`Message`** — resposta da rota `/`:

| Campo     | Tipo  | Obrigatório |
| --------- | ----- | ----------- |
| `message` | `str` | sim         |

A rota declara `response_model=Message` e `status_code=HTTPStatus.OK`, então a documentação automática já descreve corretamente o formato da resposta.

### Documentação automática

Com o servidor rodando:

- `http://127.0.0.1:8000/docs` — Swagger UI (permite testar os endpoints)
- `http://127.0.0.1:8000/redoc` — Redoc (documentação para leitura)
- `http://127.0.0.1:8000/openapi.json` — especificação OpenAPI

### Tecnologias Utilizadas

- **FastAPI**: framework web para construção da API
- **Pydantic**: criação dos schemas e validação dos dados
- **Python >= 3.14**: linguagem de programação
- **pytest / pytest-cov**: testes e cobertura (desenvolvimento)

## Planejado para o Futuro

Este projeto tem como objetivo evoluir para um organizador completo de metadados MP3 com as seguintes funcionalidades:

- **Leitura de metadados MP3**: extrair tags ID3 (título, artista, álbum, ano, gênero, número da faixa) dos arquivos MP3
- **Edição de metadados**: atualizar tags de metadados para arquivos MP3 individuais ou em lote
- **Organização de arquivos**: renomear e mover arquivos com base em seus metadados
- **Visualização de coleção**: exibir informações organizadas sobre sua coleção MP3
- **Busca e filtro**: pesquisar e filtrar arquivos por atributos de metadados

## Instalação

```bash
# Clone o repositório
git clone https://github.com/lMario09/sistema-mp3.git
cd sistema-mp3

# Com Poetry
poetry install

# Ou com pip
py -m pip install fastapi uvicorn pytest pytest-cov
```

## Como usar

```bash
# Com uvicorn (sem o extra [standard] do FastAPI)
py -m uvicorn fast_zero.app:app --reload

# Ou com Poetry
poetry run fastapi dev fast_zero/app.py
```

A API estará disponível em `http://127.0.0.1:8000`.

> O comando `fastapi dev` exige o pacote `fastapi[standard]`. Se ele não estiver instalado, use o `uvicorn` diretamente como no primeiro exemplo.

## Desenvolvimento

```bash
# Executar os testes
py -m pytest -q

# Executar os testes com cobertura
py -m pytest --cov=fast_zero

# Linting
ruff check

# Formatar código
ruff format
```

## Roadmap

1. ✅ Estrutura básica do FastAPI com rotas e schemas Pydantic - CONCLUÍDO
2. 🔲 Implementar leitura de tags ID3 usando biblioteca `mutagen` ou `eyed3`
3. 🔲 Criar endpoints de metadados MP3 (`/mp3/{file_id}`, `/mp3/list`, etc.)
4. 🔲 Implementar edição de metadados
5. 🔲 Adicionar organização/renomeação de arquivos
6. 🔲 Implementar interface de busca e filtro

## Licença

Este projeto está licenciado sob a licença MIT.
