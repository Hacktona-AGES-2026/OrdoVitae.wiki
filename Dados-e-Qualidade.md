# Dados e Qualidade

Dataset do desafio: **100% sintético**, data de referência **23/10/2026**.

| Arquivo | Linhas | Conteúdo |
|---|---|---|
| `fila_cirurgica.csv` | 941 | Uma linha por solicitação: paciente, CID, dor (EVA), limitação, ASA, textos livres, prioridade manual, flags |
| `eventos_clinicos.csv` | ~1.500 | O que aconteceu na espera: biópsias, HbA1c, PS, internações, imagem, reavaliações, contatos, faltas |
| `procedimentos.csv` | 23 | Catálogo: especialidade, porte, risco cirúrgico (1–5), duração, UTI |
| `referencias/swalis.csv` | 5 | Classes de urgência A1–D com prazo máximo (15/21/60/180/360 dias) |

O dicionário completo está em [`dicionario_dados.md`](../blob/main/dicionario_dados.md).

Os CSVs também estão carregados em `database/ordovitae.sqlite3`, junto com o que foi derivado deles:

| Tabela | Linhas | Origem |
|---|---|---|
| `fila_cirurgica`, `eventos_clinicos`, `procedimentos`, `referencias_swalis` | 941 · 1.490 · 23 · 5 | carga do dataset |
| `extracoes_llm` | 2.671 campos | extração com LLM sobre os textos livres ([Extração de Achados](Extração-de-Achados#parte-2--llm-sobre-texto-livre-offline)) |
| `achados_llm` | 827 | achados extraídos pelo LLM, por código |
| `decisao_compartilhada` | 941 | motor secundário em lote ([Decisão Compartilhada](Decisão-Compartilhada)) |

## O que o dataset tem de errado — e o que fazemos

O próprio desafio avisa que os defeitos são parte do problema. Números medidos no dataset:

| Defeito | Tamanho | Tratamento no OrdoVitae |
|---|---|---|
| Prioridade manual nunca revisada | 843 de 941 | **Ignorada**: o motor não usa `prioridade_regulacao` |
| Oncológico (CID `C*`) com prioridade "baixa" | 34 de 177 | Piso **A2** para todo CID `C*` + trava da regra de ouro |
| `flag_oncologico` que contradiz o CID | 21 | **Usamos o CID, nunca a flag** |
| Biópsia positiva com CID ainda benigno/incerto | 23 | Evento vira achado `BIOPSIA_POSITIVA` → mesmo piso dos oncológicos |
| PS/internação recente com `flag_piora_clinica = nao` | 67 de 104 | **Usamos os eventos, não a flag** |
| CID sem ponto (`K409` × `K40.9`) | — | Normalização: maiúsculas, sem ponto e espaços |
| Solicitações duplicadas (mesmo paciente + procedimento) | 22 grupos | Sugestão `REMOVER` "duplicata de SOL-X" (sai a mais nova) |
| Desistência / cirurgia em outro serviço | 18 eventos + observações | Sugestão `REMOVER` com motivo registrado |
| Eventos duplicados (mesmo conteúdo, ids diferentes) | — | Deduplicação de achados por código + data |
| Eventos de solicitações que saíram da fila | — | Ignorados com registro na auditoria |
| Informação só no texto livre | — | Regras com negação + LLM opcional com trecho literal |
| Observações sem data (vazariam o futuro) | — | Chegam como evento `observacao` junto do último evento do paciente |

## Achados

Toda a informação clínica vira um **achado** (`backend/motor/modelos.py`): um código, uma dimensão,
uma data e a **evidência** (de onde veio e qual trecho).

| Dimensão | Códigos | Comportamento |
|---|---|---|
| **Gravidade** — como o paciente está | `CID_MALIGNO`, `BIOPSIA_POSITIVA`, `CID_URGENTE`, `CID_SUSPEITO`, `SINAL_ALARME`, `DOR_INTENSA`, `DOR_MODERADA`, `LIMITACAO_GRAVE`, `LIMITACAO_MODERADA` | Não decai com o tempo |
| **Deterioração** — para onde está indo | `INTERNACAO`, `PROGRESSAO_IMAGEM`, `PRONTO_SOCORRO`, `REAVALIACAO_PIORA`, `PIORA_RELATADA`, `MELHORA` | Perde metade do peso a cada 90 dias |
| **Alerta** — não pontua | `PERDA_CONTATO`, `SAIU_DA_FILA`, `HBA1C_DESCONTROLADA`, `OTIMIZAR_CLINICAMENTE`, `DADOS_INSUFICIENTES` | Vira aviso para o regulador |

Como cada achado é extraído: [Extração de Achados](Extração-de-Achados).
