# API

Código: `backend/api/` · Documentação interativa (Swagger): **`http://localhost:8000/docs`** com a API rodando.

A API é **fina**: cada rota chama um caso de uso do [serviço](Serviço-e-Regras-de-Negócio) e converte o
resultado em DTO. Não há regra de negócio aqui. JSON em **camelCase**.

## Rotas

### Integração (o simulador chama)

| Método | Rota | Corpo | Retorno |
|---|---|---|---|
| POST | `/integracao/solicitacoes` | `{dados, respostaLlm?}` | `{sugestoes: [...]}` geradas |
| POST | `/integracao/eventos` | `{dados, respostaLlm?}` | `{sugestoes: [...]}` geradas |

`dados` é a linha do CSV como objeto (mesmas colunas de `fila_cirurgica.csv` / `eventos_clinicos.csv`).

### Simulação

| Método | Rota | Corpo | Retorno |
|---|---|---|---|
| GET | `/simulacao` | — | `{hoje, autoAprovar}` (`hoje` é `null` antes da primeira solicitação) |
| PUT | `/simulacao` | `{autoAprovar}` | idem |
| POST | `/simulacao/avancar-dia` | `{dias}` (1 a 3650) | idem |

### Regulador (o front chama)

| Método | Rota | Retorno |
|---|---|---|
| GET | `/fila` | `{data, ordem: ItemFila[]}` — fila viva |
| GET | `/fila?data=2026-10-01` | a foto daquele dia (404 se não houver) |
| GET | `/fila/exportar.csv` | `fila_priorizada.csv` (download) |
| GET | `/solicitacoes/{sid}` | ficha: dados, achados com evidência, histórico de posição, sugestões |
| GET | `/sugestoes?status=pendente` | sugestões; as pendentes trazem `previa` (posição/score de → para) |
| POST | `/sugestoes/{id}/aprovar` | a sugestão aprovada |
| POST | `/sugestoes/{id}/rejeitar` | corpo `{comentario}` obrigatório |
| GET | `/alertas` | `[{tipo, solicitacaoId, detalhe, sugestaoId}]` |

## Principais formatos

**`ItemFila`** (cada posição de `/fila`):

```json
{
  "solicitacaoId": "SOL-2025-00048", "posicao": 1, "posicaoAnterior": 3,
  "classe": "A2", "score": 50.0, "diasEmFila": 607, "prazo": 21, "alemDoPrazo": 586,
  "scoreClinico": 55.6, "ordoClinico": 53.7, "risco": 0.5,
  "riscoMotivo": "paciente medio (ASA 3), procedimento medio",
  "asaEstimado": false, "oncologico": true, "provisorio": false, "critico": false
}
```

Na foto de um dia passado, só vêm os campos da foto (`solicitacaoId`, `posicao`, `posicaoAnterior`,
`classe`, `score`, `diasEmFila`, `prazo`, `alemDoPrazo`).

**`Sugestao`**: `id`, `solicitacaoId`, `tipo` (`classificacao_inicial`, `subir`, `descer`, `remover`,
`alerta`), `status` (`pendente`, `aprovada`, `rejeitada`, `substituida`), `classeDe`, `classePara`,
`ordoClinicoDe`, `ordoClinicoPara`, `urgente`, `justificativa`, `motivos` (achados com evidência),
`criadaEm`, `decididaEm`, `decididaPor`, `comentario`, `previa`.

**Erros:** `{"erro": "TransicaoInvalida", "detalhe": "sugestão 1 já está aprovada"}` com 404, 409 ou 422.

## Configuração

Tudo é ligado em um único lugar, `api/dependencias.py`:

| Variável | Padrão | Para quê |
|---|---|---|
| `ORDO_DB_URL` | `sqlite:///…/database/sistema.sqlite3` | banco do sistema |
| `ORDO_PROCEDIMENTOS` | `procedimentos.csv` da raiz | catálogo (procedimento → risco cirúrgico) |
| `ORDO_REDATOR=llm` | template | reescreve a justificativa com LLM (precisa de `GEMINI_KEY`; qualquer falha volta ao template) |
| `ORDO_CORS` | `http://localhost:5173` | origens do front |
