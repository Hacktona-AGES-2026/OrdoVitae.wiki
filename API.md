# API

Código: `backend/api/` · Documentação interativa (Swagger): **`http://localhost:8000/docs`** com a API rodando.

API **REST e fina**: cada rota chama um caso de uso do [serviço](Serviço-e-Regras-de-Negócio) e converte o
resultado em DTO, sem regra de negócio. JSON em **camelCase**.

**Toda coleção é paginada:** `limite` (padrão 50, máximo 200) e `offset`, com resposta no envelope
`{itens, total, limite, offset}`. Nenhuma rota devolve a coleção inteira.

## Integração (sistemas externos chamam)

| Método | Rota | Corpo | Retorno |
|---|---|---|---|
| POST | `/integracao/solicitacoes` | `{dados, respostaLlm?}` | **201** · `{sugestoes: [...]}` geradas |
| POST | `/integracao/eventos` | `{dados, respostaLlm?}` | **201** · `{sugestoes: [...]}` geradas |

`dados` é a linha do CSV como objeto (colunas de `fila_cirurgica.csv` / `eventos_clinicos.csv`).
`respostaLlm` são os achados de texto livre já extraídos por LLM ([Extração de Achados](Extração-de-Achados)).

## Simulação (recurso único)

| Método | Rota | Corpo | O que faz |
|---|---|---|---|
| GET | `/simulacao` | — | `{hoje, autoAprovar}` (`hoje` é `null` antes do dia zero) |
| PATCH | `/simulacao` | `{autoAprovar?, avancarDias?, hoje?, modo?}` | liga/desliga a aprovação automática e/ou avança o relógio: `avancarDias` (N dias) ou `hoje` (até a data); `modo` `passo` (dia a dia, com foto) ou `rapido` (aprovação automática, só a foto final) |
| GET | `/simulacao/datas` | — | dias com foto, em ordem (a linha do tempo do front) |
| DELETE | `/simulacao` | — | **204** · zera o banco do sistema (só com `SIMULADOR=1`) |

Com `SIMULADOR=1`, cada dia avançado recebe as chegadas do dataset. Sem ele, avançar só move o relógio e
fotografa a fila — os dados chegam pelas rotas de integração.

## Fila

| Método | Rota | Retorno |
|---|---|---|
| GET | `/fila?data=&limite=&offset=` | fila viva (sem `data`) ou foto de um dia passado (404 se não houver). Posições são as da fila inteira |
| GET | `/fila/dias?de=&ate=&limite=` | fotos de até 31 dias (para o player), `limite` primeiras posições de cada dia |
| GET | `/fila.csv` | `fila_priorizada.csv` (o entregável) |

A resposta de `/fila` (`DiaFila`) traz, além da página `ordem`:

- `total`, `limite`, `offset`;
- `resumo`: `{naFila, saltos, foraDoPrazo, criticos}` do dia inteiro;
- `movimentos`: os maiores saltos do dia (5 posições ou mais).

Cada item (`ItemFila`):

```json
{
  "solicitacaoId": "SOL-2025-00048", "posicao": 1, "posicaoAnterior": 3,
  "classe": "A2", "score": 50.0, "diasEmFila": 607, "prazo": 21, "alemDoPrazo": 586,
  "scoreClinico": 55.6, "ordoClinico": 53.7, "risco": 0.5,
  "riscoMotivo": "paciente medio (ASA 3), procedimento medio",
  "asaEstimado": false, "oncologico": true, "provisorio": false, "critico": false
}
```

Na foto de um dia passado, só vêm os campos guardados na foto (`solicitacaoId`, `posicao`,
`posicaoAnterior`, `classe`, `score`, `diasEmFila`, `prazo`, `alemDoPrazo`); o resto vem `null`. A fila
**não traz dados do paciente** — eles vêm da ficha.

## Regulador

| Método | Rota | Retorno |
|---|---|---|
| GET | `/solicitacoes/{sid}` | ficha: dados como recebidos, achados com evidência, histórico de posição, sugestões |
| GET | `/solicitacoes/{sid}/decisao-compartilhada` | motor secundário com os dados recebidos até hoje ([Decisão Compartilhada](Decisão-Compartilhada)) |
| GET | `/sugestoes?status=&criadaEm=&limite=&offset=` | paginada; `status` = `pendente`, `aprovada`, `rejeitada` ou `substituida` |
| GET | `/sugestoes/{id}` | uma sugestão |
| PATCH | `/sugestoes/{id}` | corpo `{status: "aprovada"}` ou `{status: "rejeitada", comentario}` — rejeitar sem comentário → 422; decidir duas vezes → 409 |
| GET | `/alertas?tipo=&limite=&offset=` | paginada; `tipo` = `critico`, `prazo_estourado`, `sem_asa`, `perda_contato`, `hba1c_descontrolada`, `dados_insuficientes` |

**`Sugestao`**: `id`, `solicitacaoId`, `tipo` (`classificacao_inicial`, `subir`, `descer`, `remover`,
`alerta`), `status`, `classeDe`, `classePara`, `ordoClinicoDe`, `ordoClinicoPara`, `urgente`,
`justificativa`, `motivos` (achados com evidência), `criadaEm`, `decididaEm`, `decididaPor`, `comentario`.
As **pendentes** trazem também:

- `previa`: posição e score de → para;
- `ultrapassados` e `comparacao`: quantos pacientes ele passa (ou que passam à frente dele) e os 3 vizinhos
  mais próximos com o score decomposto;
- `justificativaComparativa` e `explicacao`: o texto curto para o regulador.

**Erros:** `{"erro": "TransicaoInvalida", "detalhe": "sugestão 1 já está aprovada"}` com 404, 409 ou 422.

## Configuração

Tudo é ligado em um único lugar, `api/dependencias.py`. As variáveis também são lidas de `backend/.env`
(copie `backend/.env.example`):

| Variável | Padrão | Para quê |
|---|---|---|
| `ORDO_DB_URL` | `sqlite:///…/database/sistema.sqlite3` | banco do sistema |
| `ORDO_PROCEDIMENTOS` | `procedimentos.csv` da raiz | catálogo (procedimento → risco cirúrgico) |
| `SIMULADOR=1` | desligado | liga o simulador do dataset e o `DELETE /simulacao` (só demo/desenvolvimento) |
| `ORDO_DATASET` | `database/ordovitae.sqlite3` | banco do dataset usado pelo simulador |
| `ORDO_REDATOR=llm` | template | explicação redigida por LLM (DeepSeek) |
| `DEEPSEEK_API_KEY` · `ORDO_MODELO_LLM` | — · `deepseek-flash` | chave e modelo do redator |
| `ORDO_CORS` | `http://localhost:5173` | origens do front |
