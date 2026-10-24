# Front-end

Código: `frontend/` · README detalhado: [`frontend/README.md`](../blob/main/frontend/README.md)

Painel da fila cirúrgica priorizada: **30 dias de fila**, recalculada dia a dia, com um **player** para
avançar no tempo, o **resumo do que mudou em cada dia** e o **detalhe de cada solicitação**.

## Stack

| Camada | Escolha |
|---|---|
| Build / dev server | Vite |
| UI | React 19 + TypeScript |
| Estilo | Tailwind CSS v4 |
| Componentes | shadcn/ui (sobre Base UI) |
| Gráficos | Recharts |
| Ícones | lucide-react |
| Lint | oxlint |

## Telas e interações

- **Player** flutuante: dia atual, play/pausa, velocidade, slider. Atalhos: espaço (play/pausa),
  ← / → (dia anterior/próximo).
- **Resumo do dia** (`feed-dia`): subidas de posição (com botão de aprovar), eventos, entradas e saídas.
- **Fila** em lista (15 por página) ou em cards (24 por página), com filtros por faixa, classe SWALIS e
  prazo (no prazo / fora do prazo).
- **Detalhe da solicitação** em modal.
- Tema claro/escuro.

## Estado atual: dados mock

> O front **ainda não consome a API**. Os dados vêm de `src/data/fila-30dias.json` e a priorização é
> recalculada no navegador por `src/lib/priorizacao.ts`, uma cópia temporária com regras próprias
> (faixa 1–5 → classe → índice 0–100). Essas regras **não são as do motor do backend** — o lugar
> definitivo delas é a API.

A aprovação de subidas (`src/lib/aprovacoes.ts`) é um stub: hoje tudo nasce aprovado.

## Integração com a API (próximo passo)

| No front hoje | Na API |
|---|---|
| `diasFila: DiaFila[]` calculado no navegador | `GET /fila?data=…` (um dia por chamada; fotos diárias guardadas pelo `avancar_dia`) |
| `ItemFila.posicao`, `posicaoAnterior`, `classe`, `score`, `diasEmFila`, `prazo`, `alemDoPrazo` | **mesmos nomes** no JSON da API |
| `ItemFila.idx` (número) | `solicitacaoId` (texto, ex.: `SOL-2025-00048`) |
| `faixa` (1–5) e `gravidade` | não existem na API; ela traz `oncologico`, `provisorio`, `critico`, `risco`, `scoreClinico` |
| Detalhe da solicitação | `GET /solicitacoes/{sid}` — com achados, evidência e histórico de posição |
| `useAprovacoes()` / subidas | `GET /sugestoes?status=pendente`, `POST /sugestoes/{id}/aprovar` · `/rejeitar` |
| Decisão compartilhada no modal | `src/data/decisao-compartilhada.json`, gerado por [`gerar_decisao_compartilhada.py`](Decisão-Compartilhada) |

O CORS da API já libera `http://localhost:5173` (o dev server do Vite).

## Como rodar

```bash
cd frontend
npm install
npm run dev     # http://localhost:5173
npm run build   # type-check + build de produção
npm run lint
```
