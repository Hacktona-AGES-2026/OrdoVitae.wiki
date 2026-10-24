# Arquitetura

## Visão geral

```mermaid
flowchart LR
    subgraph Origem
        EXT_SYS["Sistemas externos<br/>(produção)"]
        SIM["Simulador<br/>servico/simulador.py + infra/fonte_dataset.py<br/>(só com SIMULADOR=1)"]
        REP["scripts/replay_servico.py<br/>(dataset inteiro, em lote)"]
    end

    subgraph Backend["backend/"]
        API["api/<br/>FastAPI REST"]
        SVC["servico/<br/>casos de uso + regras de negócio"]
        EXT["extracao/<br/>dado bruto → achados"]
        MOT["motor/<br/>achados → classe, scores, sugestões, fila"]
        SEC["motor_secundario/<br/>decisão compartilhada"]
        RED["infra/redator.py<br/>justificativa (template ou LLM)"]
        INF["infra/<br/>SQLAlchemy"]
    end

    DB[("database/sistema.sqlite3")]
    SRC[("database/ordovitae.sqlite3<br/>dataset + extrações LLM")]
    FRONT["frontend/<br/>painel do regulador"]

    EXT_SYS -->|"POST /integracao/*"| API
    SIM --> SVC
    SRC --> SIM
    REP --> SVC
    FRONT -->|HTTP| API --> SVC
    SVC --> EXT --> MOT
    SVC --> MOT
    SVC --> SEC
    SVC --> RED
    SVC -->|portas| INF --> DB
```

## Camadas e dependências

O backend segue **portas e adaptadores**: o serviço só conhece *contratos* (`servico/portas.py`), e a
infra os implementa. A seta de dependência sempre aponta para dentro:

```
api ──► servico ──► motor, motor_secundario, extracao
 │         ▲
 └──► infra┘  (infra implementa as portas do serviço; o serviço nunca importa infra)
```

| Módulo | Depende de | Não pode depender de |
|---|---|---|
| `motor/` | nada (funções puras) | banco, LLM, texto livre |
| `extracao/` | `motor.modelos` (contrato `Achado`) | banco |
| `motor_secundario/` | nada do motor principal | motor principal (isolado de propósito) |
| `servico/` | `motor`, `motor_secundario`, `extracao`, portas | `infra`, `api` |
| `infra/` | `servico` (modelos/portas), SQLAlchemy | `api` |
| `api/` | `servico`, `infra` (só em `dependencias.py`) | — |
| `frontend/` | a API (só pela camada `src/api/`) | o banco, o motor |

O **simulador** usa exatamente os mesmos casos de uso da integração real — só a **origem** dos dados é
simulada (`FonteDataset` lê o banco do dataset). Por isso o que a demo mostra é o que o sistema faria
com dados chegando de verdade.

## Fluxo de um evento

```mermaid
sequenceDiagram
    participant S as Simulador / sistema externo
    participant A as API
    participant SV as Serviço
    participant E as Extração
    participant M as Motor
    participant F as Front (regulador)

    S->>A: POST /integracao/eventos (biópsia positiva) → 201
    A->>SV: receber_evento(dados, resposta_llm)
    SV->>SV: idempotência e paciente ativo?
    SV->>E: extrair_evento → [BIOPSIA_POSITIVA]
    SV->>M: avaliar(achados até hoje) → classe A2, estado clínico
    SV->>M: decidir(estado aprovado, achados novos) → SUBIR C→A2
    SV->>SV: substitui pendente antiga, grava sugestão + auditoria
    F->>A: GET /sugestoes?status=pendente
    A->>SV: prévia de posição + quem ele ultrapassa + explicação redigida
    F->>A: PATCH /sugestoes/{id} {status: "aprovada"}
    A->>SV: aprovar_sugestao → estado aprovado muda → fila oficial muda
```

## Estrutura do repositório

```
OrdoVitae/
├── backend/
│   ├── api/                 FastAPI: rotas REST, DTOs, handler de erros, injeção de dependências
│   ├── servico/             casos de uso, portas, regras, simulador
│   ├── infra/               ORM, repositórios, unidade de trabalho, relógio, redator, fonte do dataset
│   ├── extracao/            extrator por regras (+ achados de LLM pré-computados)
│   ├── motor/               avaliação, decisor, fila, risco, config
│   ├── motor_secundario/    decisão compartilhada e adesão
│   ├── scripts/             replay pelo serviço, extração com LLM, decisão compartilhada em lote
│   ├── tests/               unittest (motor, extração, serviço, infra, API, simulador, ponta a ponta)
│   └── .env.example         variáveis do redator LLM e do simulador
├── frontend/                Vite + React 19 + TanStack Query + Tailwind v4 + shadcn/ui
├── database/                sistema.sqlite3 (sistema) e ordovitae.sqlite3 (dataset + LLM)
├── docs/                    spec_extracao.md e apresentacao/ (slides e roteiro do pitch)
├── spikes/                  experimentos que calibraram o motor
├── fila_cirurgica.csv, eventos_clinicos.csv, procedimentos.csv, referencias/swalis.csv
└── verificar_fila_priorizada.py   verificador oficial do desafio
```
