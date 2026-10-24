# Como Rodar

Pré-requisitos: **Python 3.14** (recomendado via [`uv`](https://docs.astral.sh/uv/)) e **Node.js** para o front.
Os exemplos usam o Python do `.venv` no Windows (`.venv/Scripts/python`); no Linux/macOS troque por
`.venv/bin/python`. Variáveis de ambiente estão no formato bash (`VAR=valor comando`); no PowerShell, use
`$env:VAR = "valor"` antes do comando.

## 1. Ambiente do backend

Da raiz do repositório:

```bash
uv venv --python 3.14 .venv
uv pip install --python .venv -r requirements.txt
```

Opcional — explicação redigida por LLM: copie `backend/.env.example` para `backend/.env` e preencha
`DEEPSEEK_API_KEY`. Sem chave, a API usa o template.

## 2. Demonstração: API com o simulador + front

**Terminal 1 — API** (de dentro de `backend/`). Use um banco próprio para não sujar o
`database/sistema.sqlite3` versionado:

```bash
SIMULADOR=1 ORDO_DB_URL=sqlite:///../database/dev.sqlite3 ../.venv/Scripts/python -m uvicorn api.main:app --port 8000
```

**Terminal 2 — preparar a demo.** Zera, avança rápido até perto do fim do dataset (≈ 30 s) e desliga a
aprovação automática, para as sugestões novas ficarem pendentes:

```bash
curl -X DELETE localhost:8000/simulacao
curl -X PATCH localhost:8000/simulacao -H "Content-Type: application/json" -d '{"hoje":"2026-09-15","modo":"rapido"}'
curl -X PATCH localhost:8000/simulacao -H "Content-Type: application/json" -d '{"autoAprovar":false}'
```

**Terminal 3 — front:**

```bash
cd frontend
npm install
npm run dev     # http://localhost:5173
```

Daí em diante a tela conduz: **Simular +1 dia** (ou play no último dia) avança a simulação, e as
sugestões do motor aparecem nos cards para aprovar ou rejeitar.

API em `http://localhost:8000` · Swagger em `http://localhost:8000/docs`.

## 3. Gerar e validar o `fila_priorizada.csv`

```bash
cd backend
../.venv/Scripts/python -m scripts.replay_servico ../fila_priorizada.csv
cd ..
.venv/Scripts/python verificar_fila_priorizada.py fila_priorizada.csv
```

Com a API rodando, o mesmo CSV sai em `GET /fila.csv`.

## 4. Testes

```bash
cd backend
../.venv/Scripts/python -m unittest discover -s tests -t .              # ~2 s
ORDO_E2E=1 ../.venv/Scripts/python -m unittest tests.test_ponta_a_ponta  # ~45 s, replay + verificador
```

## 5. Ferramentas avulsas

| Comando (de `backend/`) | Para quê |
|---|---|
| `../.venv/Scripts/python demo_extracao.py` | ver os achados extraídos do dataset |
| `../.venv/Scripts/python scripts/extrair_llm.py --help` | extração com LLM (OpenAI-compatível, DeepSeek ou Gemini) |
| `../.venv/Scripts/python scripts/gerar_decisao_compartilhada.py` | motor de decisão compartilhada em lote |
| `../.venv/Scripts/python -m infra.db` | recriar o `sistema.sqlite3` vazio |

Não commite os arquivos gerados localmente (`database/dev.sqlite3`, `fila_priorizada.csv`).
