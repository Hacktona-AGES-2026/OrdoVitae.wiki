# Extração de Achados

Código: `backend/extracao/extrator.py` · Spec: [`docs/spec_extracao.md`](../blob/main/docs/spec_extracao.md)

A extração recebe **um dado novo** (uma solicitação ou um evento) e devolve uma lista de
[achados](Dados-e-Qualidade#achados). Ela é a única parte que lê texto livre. O motor só entende achados.

```
dado novo ──► extrair_solicitacao / extrair_evento ──► list[Achado] ──► motor
```

Cada achado carrega a **evidência**: a fonte (`solicitacao`, `evento`, `observacao`), a referência
(`SOL-…:campo` ou `EVT-…`) e o trecho que o sustenta. É isso que aparece na justificativa da sugestão.

## Parte 1 — regras determinísticas

### Solicitação (data do achado = data de entrada na fila)

| Condição | Achado |
|---|---|
| CID começa com `C` | `CID_MALIGNO` |
| CID entre `D37` e `D48`, ou `R91` | `CID_SUSPEITO` |
| CID em `I200, K403, K400, K420, K430, K800, N132, I832` | `CID_URGENTE` |
| Dor EVA ≥ 7 / entre 4 e 6 | `DOR_INTENSA` / `DOR_MODERADA` |
| Limitação grave / moderada | `LIMITACAO_GRAVE` / `LIMITACAO_MODERADA` |
| Justificativa com menos de 30 caracteres | `DADOS_INSUFICIENTES` (alerta) |
| Termo de alarme na justificativa (icterícia, perda ponderal, encarceramento, melena, síncope, angina instável…) | `SINAL_ALARME` com o trecho |
| "internação recente" na justificativa | `INTERNACAO` |

**Negações:** "sem sinais de encarceramento", "sem icterícia" e similares **não** viram sinal de alarme.

Nunca são usados: `flag_oncologico`, `prioridade_regulacao`, sexo, idade, município.

### Evento (data do achado = data do evento)

| Tipo / resultado | Achado |
|---|---|
| `biopsia` / `positivo` | `BIOPSIA_POSITIVA` |
| `pronto_socorro` | `PRONTO_SOCORRO` |
| `internacao` | `INTERNACAO` |
| `exame_imagem` / `progressao` | `PROGRESSAO_IMAGEM` |
| `consulta_reavaliacao` / `piora` · `melhora` | `REAVALIACAO_PIORA` · `MELHORA` |
| `contato_telefonico` / `relata_piora` · `relata_melhora` | `PIORA_RELATADA` · `MELHORA` |
| `contato_telefonico` / `nao_atendeu`, `falta` | `PERDA_CONTATO` (alerta) |
| `contato_telefonico` / `desistiu` · `informou_cirurgia_outro_servico` | `SAIU_DA_FILA` (alerta) |
| `hba1c` com valor > 8,5% | `HBA1C_DESCONTROLADA` (**só alerta**, não reordena) |
| `observacao` (texto livre da regulação) | regras de observação (abaixo) |

### Observações

Observações não têm data. Para não "vazar o futuro", elas chegam como evento `tipo_evento =
"observacao"` junto do **último evento do paciente** (sem eventos: no último dia). As regras:

| Texto | Achado |
|---|---|
| "interna…" | `INTERNACAO` |
| "piora" | `PIORA_RELATADA` |
| emagrecimento, perda de peso, perda ponderal | `SINAL_ALARME` |
| "foi ao PS", idas à emergência | `PRONTO_SOCORRO` |
| desistiu, retirada da fila, operou pelo convênio, outro serviço, não deseja mais operar | `SAIU_DA_FILA` |
| telefone fora de área, número não existe, mudou de endereço, sem retorno | `PERDA_CONTATO` |

## Parte 2 — LLM sobre texto livre (offline)

Script: `backend/scripts/extrair_llm.py`. Roda **uma vez, fora do fluxo**, sobre justificativas,
descrições e observações, e grava o resultado na tabela `extracoes_llm` de `database/ordovitae.sqlite3`.
O simulador envia esse resultado junto de cada dado (`resposta_llm`). Nada no fluxo principal chama LLM
para extrair achados em tempo real.

**Execução sobre o dataset** (log completo em `backend/relatorio_extracao_llm.txt`):

| | |
|---|---|
| Modelo | `deepseek-chat` |
| Textos únicos enviados | 950 (cobrindo 2.623 campos do banco) |
| Campos com pelo menos um achado | 771 |
| Tokens | 471 mil de entrada · 14 mil de saída |
| Custo | US$ 0,07 (cerca de R$ 0,40) |
| Tempo | 2,3 minutos |

- **Provedores:** compatíveis com OpenAI (OpenAI, Groq, OpenRouter, DeepSeek, Ollama) ou Gemini;
  sem dependências obrigatórias (usa `urllib`). Tem modo de comparação lado a lado regex × LLM.
- **Códigos permitidos ao LLM:** só os que dependem de texto (`SINAL_ALARME`, `BIOPSIA_POSITIVA`,
  `INTERNACAO`, `PRONTO_SOCORRO`, `PROGRESSAO_IMAGEM`, `REAVALIACAO_PIORA`, `PIORA_RELATADA`, `MELHORA`,
  `PERDA_CONTATO`, `SAIU_DA_FILA`, `HBA1C_DESCONTROLADA`). CID, dor e limitação vêm sempre por regra.
- **Anti-alucinação:** o achado do LLM só é aceito se o `trecho` citado existir **literalmente** no
  texto original e o código for válido; data inventada não entra (sem data → `null`).
- **Regra vence LLM:** se o LLM achar algo sem data que a regra já registrou (ex.: "foi ao PS" e há
  evento de PS), o achado do LLM é descartado (`motor.avaliacao.deduplicar`). A mesma deduplicação vale
  para os achados novos de um evento, então regra e LLM descrevendo o mesmo fato geram um motivo só na
  sugestão.
- **LLM não decide a regra de ouro:** o critério de "sem urgência clínica" usado pela trava ignora
  achados de LLM e de observação (ver [Serviço e Regras de Negócio](Serviço-e-Regras-de-Negócio#trava-da-regra-de-ouro-e-sem-urgência)).

## Ferramentas

- `backend/demo_extracao.py` — mostra os achados extraídos de solicitações do dataset.
- Testes: `backend/tests/test_extracao.py`.
