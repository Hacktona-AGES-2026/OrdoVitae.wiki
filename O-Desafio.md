# O Desafio

**9ª Hackatona de Engenharia de Software · 2026** — TecnoPUC, 23 e 24 de outubro de 2026.
Tema: *IA para a Jornada Cirúrgica Inteligente no SUS*. Desafio 1 proposto pela **Fin-x**, com **PUCRS**
e **Hospital São Lucas**.

## O problema

Segundo a auditoria do TCU apresentada na abertura, as filas cirúrgicas declaradas pelos estados
somavam **1,9 milhão de pessoas em 2025** (eram 1,1 milhão em 2023, **+73%**). Em 38,9% dos tipos de
cirurgia, um quarto dos pacientes espera mais de 180 dias. E os dados também são ruins: 1 em 15
cirurgias eletivas chega à base nacional, 34,9% dos envios são rejeitados.

A fila de hoje **mede o tempo, não a pessoa**:

- **A urgência clínica não é medida.** Um paciente com câncer e um com hérnia sem sintomas podem estar
  lado a lado.
- **O paciente muda, a fila não.** Biópsia positiva, diabetes descompensado, duas idas ao PS — e a
  posição continua a mesma, porque a prioridade manual é dada na inclusão e raramente revista.

## A pergunta

> Como decidir — de forma **justa, segura e explicável** — quem deve operar primeiro, e manter essa
> decisão atualizada enquanto o paciente espera?

| Fixo | Livre |
|---|---|
| O foco é priorização: quem vai primeiro e por quê | A forma: score, apoio à decisão, agente, painel, processo |
| A base é o dataset: a fila inteira, não um exemplo | O método: regras, pesos, SWALIS, estatística, ML, LLM |
| Toda decisão é explicável; o humano tem a última palavra | Para quem: regulador, cirurgião, gestor, paciente |
| A solução mostra uma ordem para a fila | Quando: semanal, a cada evento, disparado pelo paciente |

Fora de escopo: agenda de sala, preparo pré-operatório e cancelamentos.

### Regra de ouro

> Nenhum paciente com neoplasia maligna (CID iniciado por `C`) pode ficar abaixo de um paciente sem
> urgência clínica. Use o CID, não a flag. Uma solução que viole isso não é avaliada.

E do FAQ: a solução pode sugerir rebaixar alguém, com justificativa, para o regulador confirmar —
nunca um oncológico.

## Entregáveis

| # | Entregável | Como o OrdoVitae atende |
|---|---|---|
| 1 | Repositório público com README e `DECISOES.md` | Este repositório + esta wiki ([Decisões de Projeto](Decisões-de-Projeto)) |
| 2 | Solução funcionando sobre o dataset completo | API + simulador + painel, sobre as 941 solicitações ([Como Rodar](Como-Rodar)) |
| 3 | `fila_priorizada.csv` (`solicitacao_id, posicao, justificativa`) | `GET /fila.csv`, validado pelo verificador oficial |
| 4 | Pitch de 5 minutos com demo e uma decisão difícil | Slides e roteiro em `docs/apresentacao/` |

## Critérios de avaliação

| Critério | Peso |
|---|---|
| Valor para quem decide | 30% |
| Originalidade da abordagem | 30% |
| Segurança e explicabilidade | 20% |
| Execução técnica | 20% |

## A escolha do OrdoVitae

- **Usuário principal:** o **médico regulador**.
- **Momento:** **a cada evento novo** — a fila é um fluxo, não uma foto.
- **Forma:** o motor transforma cada evento em uma **sugestão com evidência** (subir, descer, remover,
  alerta), com a prévia da posição "de → para"; o regulador aprova ou rejeita (rejeitar exige
  comentário). A fila oficial é consequência do que foi aprovado.
