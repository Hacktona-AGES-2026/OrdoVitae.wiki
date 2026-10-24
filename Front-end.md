# Front-end

Código: `frontend/` · README detalhado: [`frontend/README.md`](../blob/main/frontend/README.md)

Painel do **médico regulador**. Mostra a **linha do tempo** da fila (uma foto por dia, guardada pelo
backend), o que mudou em cada dia, as **sugestões do motor para aprovar ou rejeitar** e a **ficha
completa** de cada solicitação. Consome a [API](API) — não há mais dados mockados no front.

## Stack

| Camada | Escolha |
|---|---|
| Build / dev server | Vite |
| UI | React 19 + TypeScript |
| Dados do servidor | TanStack Query (cache, pré-carregamento, mutações) |
| Estilo | Tailwind CSS v4 |
| Componentes | shadcn/ui (sobre Base UI) |
| Gráficos | Recharts |
| Ícones | lucide-react |
| Lint | oxlint |

## O que a tela faz

- **Linha do tempo com player:** navega pelos dias com foto, com play/pausa e velocidade. No último dia,
  o play (ou **"Simular +1 dia"**) avança a simulação: o backend recebe as chegadas do dia seguinte e
  fotografa a fila.
- **Chave "Aprovação automática"** no cabeçalho: desligada, as sugestões do motor ficam pendentes para o
  regulador.
- **Resumo do dia:** sugestões do motor e os saltos na fila (5 posições ou mais).
- **Aprovar na lista:** o card com sugestão pendente ganha borda âmbar e um bloco com tipo, classe de → para,
  prévia de posição, motivos e a explicação, com **Aprovar** e **Rejeitar** (comentário obrigatório).
- **Card do paciente:** posição, score **clínico** e de **risco** lado a lado, flag **CRÍTICO** em vermelho e
  faixa cinza-azulada quando há `DADOS_INSUFICIENTES`. Os cards **se movem animados** quando o dia muda ou
  uma aprovação reordena a fila.
- **Ficha (modal):** scores, histórico de posição, achados com evidência, dados e sugestões. No topo, o
  **card roxo da decisão compartilhada**, com o aviso de apoio de LLM. Vista num dia passado, o que
  aconteceu depois daquele dia aparece esmaecido.
- Lista (15 por página) ou cards (24 por página), tema claro/escuro e link para baixar o
  `fila_priorizada.csv`.
- **Estados de erro próprios:** API fora do ar, simulação vazia, dia sem foto e erro genérico.

## Como fala com a API

Regra de dependência: **componentes → `lib/apresentacao` e `api/consultas` → `api/cliente` → backend**.
Componentes não chamam `fetch`.

| Tela | Rota |
|---|---|
| "Hoje" e chave de aprovação automática | `GET /simulacao` · `PATCH /simulacao {autoAprovar}` |
| Dias da linha do tempo | `GET /simulacao/datas` |
| Simular +1 dia | `PATCH /simulacao {avancarDias: 1}` |
| Fila do dia (viva ou foto) | `GET /fila?data=&limite=&offset=` |
| Ficha | `GET /solicitacoes/{sid}` |
| Decisão compartilhada | `GET /solicitacoes/{sid}/decisao-compartilhada` |
| Sugestões do dia e pendentes | `GET /sugestoes?criadaEm=` · `GET /sugestoes?status=pendente` |
| Aprovar / Rejeitar | `PATCH /sugestoes/{id} {status, comentario?}` |
| Alertas | `GET /alertas` |
| Baixar CSV | `GET /fila.csv` |

**Cache (TanStack Query):** foto de dia passado nunca expira (é imutável); fila de hoje, 30 s; ficha,
5 min (invalidada ao decidir); sugestões, 1 min. O player **pré-carrega os 3 dias seguintes** e só avança
quando o próximo dia chegou, para a reprodução não travar esperando a rede.

**Tratamento dos dados:** a ficha traz a linha crua do CSV; `lib/apresentacao.ts` normaliza idade e dor
em número, CID com ponto (`K409` → `K40.9`) e município em caixa de título.

## Como rodar

```bash
cd frontend
npm install
npm run dev     # http://localhost:5173
```

A URL da API vem de `VITE_API_URL` (padrão `http://localhost:8000`; ver `frontend/.env.example`). Para ter
dados na tela, suba a API com o simulador — passo a passo em [Como Rodar](Como-Rodar).
