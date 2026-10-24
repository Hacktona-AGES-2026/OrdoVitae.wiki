# Testes e Validação

## Suíte automatizada

**104 testes** (`unittest`, sem dependências além do `requirements.txt`), de dentro de `backend/`:

| Arquivo | Testes | O que garante |
|---|---|---|
| `test_motor.py` | 24 | pisos de classe, sem contagem dupla, decaimento, risco, ordenação, trava da regra de ouro, prévia de posição e comparação |
| `test_extracao.py` | 12 | regras de CID, dor, limitação, alarme com negação, eventos, observação como evento, achados de LLM |
| `test_servico.py` | 26 | **uma regra de negócio por teste** (classe provisória, substituição, idempotência, saídas, duplicata, rejeição, aprovação automática, alertas, foto diária, exportação) |
| `test_infra.py` | 13 | **teste de contrato** — a mesma bateria roda contra os repositórios em memória e contra o SQLite; conversores ida e volta; redator LLM caindo no template |
| `test_api.py` | 6 | fluxo simulador + regulador pelas rotas, coleções paginadas, datas com foto, decisão compartilhada, aprovação automática, erros 404/409/422 |
| `test_simulador.py` | 8 | observação chega como evento, nenhum evento chega antes de acontecer, ordem dentro do dia, achados de LLM anexados, dia zero, avanço rápido que restaura a aprovação automática, rotas só existem com `SIMULADOR=1` |
| `test_motor_secundario.py` | 6 | cenários de adesão, preferência e conflito clínico |
| `test_ponta_a_ponta.py` | 1 | o dataset inteiro pelo serviço → CSV → **verificador oficial** (opt-in, `ORDO_E2E=1`) |

(A soma por arquivo é 96; o total roda 104 porque os testes de contrato rodam duas vezes.)

**Teste de contrato:** os testes do serviço usam repositórios em memória (`tests/fakes.py`). Para isso
não esconder bugs, a mesma bateria roda contra os fakes e contra o banco real — se as duas passam, os
fakes se comportam igual ao SQLite.

## Validação sobre o dataset

Replay das 941 solicitações e ~1.500 eventos pelo serviço, com aprovação automática, até 23/10/2026,
verificado por `verificar_fila_priorizada.py` (o verificador oficial do desafio):

```
RESULTADO: OK — regra de ouro respeitada e formato válido
- posição mediana dos oncológicos: 226 de 895
- oncológicos no primeiro terço: 82%
- pacientes com PS/internação nos últimos 180 dias na primeira metade: 100%
- pacientes sem urgência clínica no último terço: 90%
```

**46 solicitações saíram da fila**, todas por sugestão `REMOVER` aprovada e com motivo registrado:
22 duplicatas, 18 desistências e 6 cirurgias em outro serviço. Os oncológicos fora do arquivo que o
verificador aponta são duplicatas — a solicitação original de cada um continua na fila.

## Spikes (experimentos que calibraram o motor)

Em `spikes/`, rodando o extrator real sobre o dataset:

| Spike | Pergunta | O que informou |
|---|---|---|
| `spike_ordoscore.py` | O que move pacientes na fila? Quantas sugestões por dia? | Volume de sugestões e o desenho do OrdoScore |
| `calibrar_p_piora.py` | Dá para estimar a chance de piora? | Tabela P(piora em 90d) por nº de pioras recentes |
| `spike_parametro_classe.py` | Classe como grupo ou como parâmetro? | Parâmetro com peso dobrado: oncológicos abaixo de sem-urgência caem de 100 para 4 |
| `spike_risco.py` | Risco subtrai ou multiplica? Com que peso? | Multiplica, a 20% |
| `replay.py` | A regra de ouro vale em todos os dias? | A trava não precisa agir em nenhum dos 725 dias do replay |
| `gerar_fila_spike.py` | Baseline do `fila_priorizada.csv` | — |
