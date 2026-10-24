# Arquitetura

## Visão geral

```mermaid
flowchart LR
    subgraph Origem
        SIM["Simulador / sistemas externos"]
        REP["scripts/replay_servico.py<br/>(dataset inteiro, em processo)"]
    end

    subgraph Backend["backend/"]
        API["api/<br/>FastAPI fina"]
        SVC["servico/<br/>casos de uso + regras de negócio"]
        EXT["extracao/<br/>dado bruto → achados"]
        MOT["motor/<br/>achados → classe, scores, sugestões, fila"]
        INF["infra/<br/>SQLAlchemy"]
        SEC["motor_secundario/<br/>decisão compartilhada"]
    end

    DB[("database/sistema.sqlite3")]
    SRC[("database/ordovitae.sqlite3<br/>(dataset bruto)")]
    FRONT["frontend/<br/>painel do regulador"]

    SIM -->|HTTP| API --> SVC
    REP --> SVC
    SVC --> EXT --> MOT
    SVC --> MOT
    SVC -->|portas| INF --> DB
    SRC --> SEC
    SEC -.->|JSON| FRONT
    FRONT -.->|integração pendente| API
```

## Camadas e dependências

O backend segue **portas e adaptadores**: o serviço só conhece *contratos* (`servico/portas.py`), e a
infra os implementa. A seta de dependência sempre aponta para dentro:

```
api ──► servico ──► motor, extracao
 │         ▲
 └──► infra┘  (infra implementa as portas do serviço; o serviço nunca importa infra)
```

| Módulo | Depende de | Não pode depender de |
|---|---|---|
| `motor/` | nada (funções puras) | banco, LLM, texto livre |
| `extracao/` | `motor.modelos` (contrato `Achado`) | banco |
| `servico/` | `motor`, `extracao`, portas | `infra`, `api` |
| `infra/` | `servico` (modelos/portas), SQLAlchemy | `api` |
| `api/` | `servico`, `infra` (só em `dependencias.py`) | — |

Isso permite testar o serviço inteiro com repositórios em memória e trocar o banco sem tocar em regra
de negócio (ver [Testes e Validação](Testes-e-Validação)).

## Fluxo de um evento

```mermaid
sequenceDiagram
    participant S as Simulador
    participant A as API
    participant SV as Serviço
    participant E as Extração
    participant M as Motor
    participant R as Regulador

    S->>A: POST /integracao/eventos (biópsia positiva)
    A->>SV: receber_evento(dados)
    SV->>SV: idempotência e paciente ativo?
    SV->>E: extrair_evento → [BIOPSIA_POSITIVA]
    SV->>M: avaliar(achados até hoje) → classe A2, score
    SV->>M: decidir(estado aprovado, achados novos) → SUBIR C→A2
    SV->>SV: substitui pendente antiga, grava sugestão + auditoria
    R->>A: GET /sugestoes?status=pendente (prévia de posição #212 → #18)
    R->>A: POST /sugestoes/{id}/aprovar
    A->>SV: aprovar_sugestao → estado aprovado muda → fila oficial muda
```

## Estrutura do repositório

```
OrdoVitae/
├── backend/
│   ├── api/                 FastAPI: rotas, DTOs, handler de erros, injeção de dependências
│   ├── servico/             casos de uso, portas, regras, modelos do serviço
│   ├── infra/               ORM, repositórios, unidade de trabalho, relógio, redator
│   ├── extracao/            extrator por regras (+ achados de LLM pré-computados)
│   ├── motor/               avaliação, decisor, fila, risco, config
│   ├── motor_secundario/    decisão compartilhada e adesão
│   ├── scripts/             replay pelo serviço, extração com LLM, decisão compartilhada
│   └── tests/               unittest (motor, extração, serviço, infra, API, ponta a ponta)
├── frontend/                Vite + React 19 + Tailwind v4 + shadcn/ui
├── database/                sistema.sqlite3 (sistema) e ordovitae.sqlite3 (dataset)
├── spikes/                  experimentos que calibraram o motor
├── docs/spec_extracao.md    spec do módulo de extração
├── fila_cirurgica.csv, eventos_clinicos.csv, procedimentos.csv, referencias/swalis.csv
└── verificar_fila_priorizada.py   verificador oficial do desafio
```
