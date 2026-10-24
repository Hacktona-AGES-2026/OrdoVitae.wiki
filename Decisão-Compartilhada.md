# Decisão Compartilhada

Código: `backend/motor_secundario/` · Script: `backend/scripts/gerar_decisao_compartilhada.py`

Um **motor secundário, isolado do motor principal**: não mexe na ordem da fila nem nos contratos do
motor. Ele responde duas perguntas para o médico regulador:

1. Existe algum fator de **adesão ao tratamento**, **preferência** ou **barreira** do paciente que
   precisa ser conversado?
2. Essa escolha do paciente é **clinicamente segura** (pode-se pactuar um adiamento ou tratamento
   conservador) ou há **conflito clínico** (quadro oncológico/urgente onde adiar coloca a vida em risco)?

## Fatores identificados

| Categoria | Códigos | Exemplo no texto |
|---|---|---|
| Quebra de adesão | `INTERRUPCAO_MEDICACAO`, `DESCONTROLE_METABOLICO_DIETA`, `TABAGISMO_ATIVO_ORIENTADO`, `FALTA_NAO_JUSTIFICADA` | "ficou sem insulina", "tabagista ativo, orientado a cessar" |
| Manejo de medicação | `SUSPENSAO_ANTICOAGULANTE` | "anticoagulante oral, orientar suspensão pré-op" |
| Melhora conservadora | `MELHORA_COM_REMEDIO` | "melhorou com remédio" |
| Adesão positiva | `ADESAO_COMPROVADA` | "aderiu ao tratamento, glicemias controladas" |
| Preferência do paciente | `PEDIDO_JANELA_FERIAS`, `CIRURGIA_POR_DESEJO_PACIENTE` | "pede cirurgia no período de férias" |
| Barreira logística/social | `BARREIRA_TRANSPORTE_TFD`, `VULNERABILIDADE_REDE_APOIO` | "necessita TFD", "mora sozinha" |

## Validação clínica

Antes de aceitar uma preferência ou percepção do paciente, o motor verifica a **gravidade crítica**:
CID maligno, lesão suspeita, CID urgente, biópsia positiva, sinal de alarme, internação ou progressão
em imagem. Se houver, o item é marcado com `conflito_clinico` — por exemplo, paciente oncológico pedindo
para operar só nas férias.

Cada avaliação traz:

- `status_adesao`: `conflito_decisao`, `quebra_adesao`, `reavaliar_indicacao`, `alerta_manejo`,
  `barreira_social`, `adesao_positiva`, `preferencia_valida` ou `padrao`;
- `nivel_atencao_maximo`: `critico`, `moderado`, `informativo` ou `nenhum`;
- os itens, cada um com descrição médica, **conduta recomendada** e **trecho de evidência**.

## Na API

```
GET /solicitacoes/{sid}/decisao-compartilhada
```

O serviço (`consultar_decisao_compartilhada`) monta a entrada do motor **só com o que o sistema já
recebeu até hoje** — a solicitação, os eventos clínicos, as observações que chegaram como evento e os
achados de LLM daquele paciente. Assim, a avaliação não "sabe o futuro" durante a simulação. A resposta
traz `usouLlm` e `dataReferencia`.

No front, aparece como o **card roxo no topo da ficha do paciente**, com o aviso de que é gerado com
apoio de LLM e está sujeito a erros.

## Em lote

```bash
cd backend
../.venv/Scripts/python scripts/gerar_decisao_compartilhada.py
```

Avalia as 941 solicitações a partir de `database/ordovitae.sqlite3` (incluindo `achados_llm`), grava a
tabela `decisao_compartilhada` no mesmo banco e exporta `frontend/src/data/decisao-compartilhada.json`.
Serve para análise do dataset inteiro; o front usa a rota da API.

Testes: `backend/tests/test_motor_secundario.py`.
