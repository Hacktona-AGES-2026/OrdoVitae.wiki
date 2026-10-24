# Banco de Dados

O projeto usa **dois bancos SQLite** com papéis diferentes:

| Banco | Papel | Quem escreve |
|---|---|---|
| `database/ordovitae.sqlite3` | **Fonte do dataset**: as tabelas brutas (`fila_cirurgica`, `eventos_clinicos`, `procedimentos`, `referencias_swalis`) | carga do dataset; o motor secundário grava `decisao_compartilhada` |
| `database/sistema.sqlite3` | **Estado do sistema**: o que foi recebido, avaliado, sugerido e decidido | o serviço, via `backend/infra/` |

O sistema **não lê** o banco do dataset: os dados chegam pela integração (API ou replay), como
chegariam de um sistema real.

## Banco do sistema

SQLAlchemy 2 (declarativo, `Mapped[...]`), em `backend/infra/orm.py`. Enums são gravados como texto e
datas como `Date`. O arquivo é versionado vazio, só com o schema; para recriar:
`python -m infra.db` (de dentro de `backend/`).

| Tabela | Chave | O que guarda |
|---|---|---|
| `solicitacoes` | `solicitacao_id` | paciente, procedimento, data de entrada e o **registro bruto inteiro** (JSON) |
| `eventos` | `evento_id` | tipo, data e o registro bruto (JSON) |
| `achados` | id | código, dimensão, data, evidência (fonte, ref, trecho), origem, confiança. **Único por (solicitação, chave)** — reenvio não duplica |
| `estados` | `solicitacao_id` | classe e estado clínico aprovados (ou provisórios), risco, ASA (e se foi estimado) |
| `sugestoes` | id | tipo, classe de/para, estado clínico de/para, justificativa, **motivos (achados inteiros em JSON)**, status, quem decidiu, quando, comentário |
| `saidas` | `solicitacao_id` | motivo (`desistencia`, `outro_servico`, `duplicata`), justificativa, data |
| `historico_fila` | (data, `solicitacao_id`) | posição, score e classe — uma foto por dia |
| `auditoria` | id | data, ação, solicitação, detalhe, autor |
| `simulacao` | id = 1 | data simulada de hoje e a flag de aprovação automática |

**Por que achados e motivos inteiros em JSON:** a auditoria de uma decisão não pode depender de
joins nem mudar se outra tabela mudar — a sugestão guarda exatamente a evidência que o regulador viu.

Uma solicitação está **ativa** enquanto não tem linha em `saidas`.
