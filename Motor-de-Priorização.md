# Motor de Priorização

Código: `backend/motor/` · **Toda escolha clínica está em `motor/config.py`**, num lugar só.

O motor é feito de **funções puras**: recebe achados e devolve avaliação, sugestões e a ordem da fila.
Não lê texto, não chama LLM e não acessa banco.

| Arquivo | Etapa |
|---|---|
| `avaliacao.py` | Achados de **uma** solicitação → gravidade, deterioração, chance de piora, classe SWALIS, estado clínico |
| `risco.py` | ASA do paciente × risco do procedimento → score de risco |
| `decisor.py` | Estado aprovado × avaliação nova → sugestões com justificativa |
| `fila.py` | Score final, ordenação, trava da regra de ouro, prévia de posição, alertas |

## 1. Pontos clínicos

| Gravidade (não decai) | Pontos | Deterioração (meia-vida 90 dias) | Pontos |
|---|---|---|---|
| `CID_MALIGNO` | 6 | `INTERNACAO` | 3 |
| `BIOPSIA_POSITIVA` | 6 | `PROGRESSAO_IMAGEM` | 3 |
| `CID_URGENTE` | 6 | `PRONTO_SOCORRO` | 2 |
| `CID_SUSPEITO` | 3 | `REAVALIACAO_PIORA` | 2 |
| `SINAL_ALARME` | 3 | `PIORA_RELATADA` | 1 |
| `DOR_INTENSA` / `DOR_MODERADA` | 2 / 1 | `MELHORA` | −1 |
| `LIMITACAO_GRAVE` / `LIMITACAO_MODERADA` | 2 / 1 | | |

- **Sem contagem dupla:** achados que descrevem o mesmo fato contam uma vez só, pelo maior valor:
  {CID maligno, biópsia positiva, CID suspeito}, {dor intensa, moderada}, {limitação grave, moderada}.
  (A spike mostrou que somar CID + biópsia inflava a classe A1 de 110 para 198 pacientes.)
- **Decaimento:** um evento de deterioração vale `pontos × 0,5^(dias/90)`; melhora nunca deixa a
  deterioração negativa.
- **Chance de piora em 90 dias**, tabela empírica calibrada no dataset (`spikes/calibrar_p_piora.py`)
  pelo número de pioras nos últimos 90 dias: **0 → 3,6% · 1 → 30% · 2+ → 45,5%**.

## 2. Classe SWALIS

| Classe | Total de pontos | Prazo de referência |
|---|---|---|
| A1 | ≥ 9 | 15 dias |
| A2 | ≥ 6 | 21 dias |
| B | ≥ 4 | 60 dias |
| C | ≥ 2 | 180 dias |
| D | < 2 | 360 dias |

**Pisos — regras que nenhum peso desfaz:**

- oncológico (CID `C*` **ou** biópsia positiva) → no mínimo **A2**;
- oncológico com progressão em imagem nos últimos 180 dias → **A1**;
- CID de urgência (estrangulamento, angina instável, obstrução…) → **A1**.

## 3. Scores

```
estado clínico (0–100) = [0,35 · min(pontos/15, 1) + 0,20 · P(piora)/0,455] / 0,55

score clínico (0–100)  = [0,55 · estado/100
                          + 0,25 · 2 · urgência(classe)
                          + 0,20 · espera · (0,3 + 0,7 · urgência(classe))] / 1,25

    urgência(classe) = A1 1,0 · A2 0,8 · B 0,55 · C 0,3 · D 0
    espera           = min(dias na fila / 730, 1)

score de risco (0–1)   = [nível(ASA) + nível(procedimento)] / 2
    nível: baixo 0 · médio 0,5 · alto 1
    ASA 1–2 baixo · 3 médio · 4 alto        procedimento 1–2 baixo · 3 médio · 4–5 alto

score final            = score clínico × (1 − 0,2 · risco)
```

- **A classe é parâmetro, não grupo:** a fila não é ordenada "primeiro A1, depois A2…"; a classe entra
  no score com peso dobrado. Um paciente B que está piorando pode passar um A2 estável.
- **A espera anda sozinha** e pesa mais nas classes urgentes (de 30% do peso na D a 100% na A1).
- **Sem ASA no cadastro:** estimado pelo número de comorbidades (0 → 1; 1–2 → 2; 3+ → 3) e marcado
  como estimado, o que gera alerta.
- **Risco multiplica, não subtrai:** a spike `spikes/spike_risco.py` comparou as duas formas;
  multiplicar a 20% desloca menos a fila.

## 4. Ordem da fila

```
score final ↓ → data de entrada ↑ → solicitacao_id   e depois   trava da regra de ouro
```

**Trava da regra de ouro:** depois de ordenar, todo oncológico (pelo CID) que estiver abaixo do primeiro
paciente sem urgência clínica é movido para cima dele. Com os pisos e o peso da classe, a trava quase
nunca precisa agir (a spike mostrou 4 de 177 oncológicos dependendo dela, contra 100 sem o
parâmetro de classe) — ela existe para proteger contra pesos mal calibrados ou aprovações erradas.

**Situação crítica** (só destaque, não mexe na ordem): classe A1/A2, espera ≥ 3× o prazo da classe e
score final ≥ 85.

## 5. Decisor — de avaliação a sugestão

| Situação | Sugestão |
|---|---|
| Paciente sem estado aprovado | `CLASSIFICACAO_INICIAL` |
| Achado clínico **novo** muda a classe ou o estado clínico | `SUBIR` ou `DESCER` |
| Achado novo `SAIU_DA_FILA` | `REMOVER` |
| Achado novo de perda de contato, HbA1c alta, dados insuficientes | `ALERTA` |

- **Só achado novo gera sugestão.** O tempo passando (decaimento, prazo) nunca gera cartão sozinho —
  evita ruído para o regulador.
- `urgente` quando a sugestão leva o paciente para A1/A2.
- A justificativa é montada a partir dos achados: classe de → para, motivo da classe, gravidade,
  deterioração, chance de piora, e cada achado com data, referência e trecho.
- `prever_posicoes` calcula a **prévia** "posição de → para" de cada sugestão como se só ela fosse
  aprovada.
