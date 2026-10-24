# Como Rodar

Pré-requisitos: **Python 3.14** (recomendado via [`uv`](https://docs.astral.sh/uv/)) e **Node.js** para o front.
Os comandos abaixo usam o caminho do Python do `.venv` no Windows (`.venv/Scripts/python`); no Linux/macOS
troque por `.venv/bin/python`.

## 1. Ambiente do backend

Da raiz do repositório:

```bash
uv venv --python 3.14 .venv
uv pip install --python .venv -r requirements.txt
```

## 2. Subir a API com a fila inteira já carregada

O replay manda as 941 solicitações e os ~1.500 eventos pelo serviço, na ordem do tempo, e deixa 30 dias
de fotos da fila. De dentro de `backend/`:

```bash
../.venv/Scripts/python -m scripts.replay_servico ../dev_fila.csv --db sqlite:///../database/dev.sqlite3
ORDO_DB_URL=sqlite:///../database/dev.sqlite3 ../.venv/Scripts/python -m uvicorn api.main:app --reload
```

- API em `http://localhost:8000` · Swagger em `http://localhost:8000/docs`.
- Use um banco próprio (`ORDO_DB_URL`) para não sujar o `database/sistema.sqlite3` versionado.
- O replay usa aprovação automática: depois dele não sobram sugestões pendentes. Para ver a caixa de
  entrada do regulador, desligue (`PUT /simulacao {"autoAprovar": false}`) e envie eventos novos em
  `POST /integracao/eventos`.

Para subir a API vazia, sobre o banco do sistema: `../.venv/Scripts/python -m uvicorn api.main:app --reload`.

## 3. Gerar e validar o `fila_priorizada.csv`

```bash
cd backend
../.venv/Scripts/python -m scripts.replay_servico ../fila_priorizada.csv
cd ..
.venv/Scripts/python verificar_fila_priorizada.py fila_priorizada.csv
```

Com a API rodando, o mesmo CSV sai em `GET /fila/exportar.csv`.

## 4. Testes

```bash
cd backend
../.venv/Scripts/python -m unittest discover -s tests -t .              # ~1 s
ORDO_E2E=1 ../.venv/Scripts/python -m unittest tests.test_ponta_a_ponta  # ~45 s, replay + verificador
```

## 5. Ferramentas avulsas

| Comando (de `backend/`) | Para quê |
|---|---|
| `../.venv/Scripts/python demo_extracao.py` | ver os achados extraídos do dataset |
| `../.venv/Scripts/python scripts/extrair_llm.py --help` | extração com LLM (OpenAI-compatível ou Gemini) |
| `../.venv/Scripts/python scripts/gerar_decisao_compartilhada.py` | motor de decisão compartilhada → JSON do front |
| `../.venv/Scripts/python -m infra.db` | recriar o `sistema.sqlite3` vazio |

## 6. Front-end

```bash
cd frontend
npm install
npm run dev     # http://localhost:5173
```
