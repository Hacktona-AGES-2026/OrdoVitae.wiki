# Banco de Dados

O projeto usa **dois bancos SQLite** com papéis diferentes:

| Banco | Papel | Quem escreve |
|---|---|---|
| `database/ordovitae.sqlite3` | **Fonte do dataset**: as tabelas brutas (`fila_cirurgica`, `eventos_clinicos`, `procedimentos`, `referencias_swalis`) e o que foi derivado delas (`extracoes_llm`, `achados_llm`, `decisao_compartilhada`) | carga do dataset, `scripts/extrair_llm.py` e `scripts/gerar_decisao_compartilhada.py` |
| `database/sistema.sqlite3` | **Estado do sistema**: o que foi recebido, avaliado, sugerido e decidido | o serviço, via `backend/infra/` |

O serviço **não lê** o banco do dataset: os dados chegam pela integração (API, replay ou simulador), como
chegariam de um sistema real. Só o simulador (`infra/fonte_dataset.py`, com `SIMULADOR=1`) lê o banco do
dataset, para fazer o papel do sistema externo.

> Os dois arquivos são binários versionados no git. Duas branches que alterem o mesmo `.sqlite3` geram
> conflito que o git não consegue mesclar: alguém precisa escolher uma das versões e regenerar a outra.

## Banco do sistema

SQLAlchemy 2 (declarativo, `Mapped[...]`), em `backend/infra/orm.py`. Enums são gravados como texto e
datas como `Date`. O arquivo é versionado vazio, só com o schema; para recriar:
`python -m infra.db` (de dentro de `backend/`). Com o simulador ligado, `DELETE /simulacao` apaga e
recria todas as tabelas (`infra.db.zerar`).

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
