# Time e Processo

## Equipe Bagre

| Pessoa | Frente principal |
|---|---|
| **Enzo Picoli** | Estrutura do banco SQLite do dataset (PR #1) |
| **Francisco Rotilli** | Motor de priorização, spikes de calibração, observação como evento, simulador, API REST, justificativa comparativa e redator LLM |
| **Rodrigo Schmitt de Almeida** | Normalização e carga do dataset, extração de achados (regras + LLM) e motor de decisão compartilhada |
| **Nícolas Vargas** | Serviço, infra (banco do sistema) e API |
| **Paulo Renato Oliveira** e **Stu** | Front-end e integração do front com a API |
| **Vitor Venturini** | Apresentação e roteiro do pitch (`docs/apresentacao`) |

## Como trabalhamos

1. **Spec antes do código.** Cada módulo começou com um contrato escrito: `docs/spec_extracao.md`
   (extração), o contrato `Achado` em `motor/modelos.py`, e os documentos de serviço/API e de infra
   com as portas. Assim cada frente andou em paralelo sem esperar a outra.
2. **Spikes para decidir com dados.** Antes de fixar um peso, uma spike rodou o motor sobre o dataset
   inteiro (ver [Testes e Validação](Testes-e-Validação#spikes-experimentos-que-calibraram-o-motor)).
   Os números estão nos comentários do `motor/config.py` e em [Decisões de Projeto](Decisões-de-Projeto).
3. **Uma branch e um pull request por entrega**, revisados antes do merge na `main`.
4. **Testes em cada camada**, incluindo o teste de contrato e a validação ponta a ponta pelo verificador
   oficial.

## Linha do tempo (24/10/2026)

| Hora | Entrega | PR |
|---|---|---|
| 06:02 | Banco SQLite do dataset e normalização | #1 `sqlite_db` |
| 08:34 | Motor de achados e extração por regras | #3 `motor/extracao` |
| 08:51–09:26 | Demo da extração, extração com LLM, negações clínicas | (na `main`) |
| 10:01 | Extração com LLM (DeepSeek) executada sobre todo o dataset | (na `teste-llm`, incorporada ao #8) |
| 10:39 | Mockup do front-end | (na `main`) |
| 14:10 | Motor: OrdoScore, score de risco, fila sem agrupar por classe, HbA1c como alerta | #2 `feat/motor` |
| 14:25 | Observação chega como evento | #5 `feat/observacao-evento` |
| 15:12 | Serviço, infra SQLAlchemy e API FastAPI (5 commits, um por camada) | #6 `feat/backend` |
| 15:31 | Motor de decisão compartilhada e adesão | #7 `tomada-decisao-compar` |
| 16:44 | Simulador no backend e trava com o critério do verificador | #8 `feat/simulador` |
| 17:02 | Front integrado ao simulador, aprovação na lista, decisão compartilhada | #10 `feat/front-simulacao` |
| 17:46 | API REST paginada, justificativa comparativa redigida por LLM | #9 `feat/justificativa-comparativa` |
| 17:57 | Apresentação e roteiro do pitch | (na `main`) |
