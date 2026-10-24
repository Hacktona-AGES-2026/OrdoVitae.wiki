# Serviço e Regras de Negócio

Código: `backend/servico/casos_uso.py` (classe `ServicoFila`) · Contratos: `backend/servico/portas.py`

O serviço é **dono das regras de negócio**. Ele chama a extração, o motor e o motor secundário, e persiste
tudo pelas **portas** — nunca importa a infra. Cada caso de uso roda em uma **unidade de trabalho**:
commit explícito no fim, rollback se der erro.

## Casos de uso

| Método | O que faz |
|---|---|
| `receber_solicitacao(dados, resposta_llm=None)` | salva → extrai → calcula risco → avalia → classe **provisória** → sugere classificação inicial → checa duplicata → aprova sozinho se a simulação mandar |
| `receber_evento(dados, resposta_llm=None)` | idempotente → extrai → avalia com os achados até hoje → decide **só com os achados novos** → substitui pendente |
| `aprovar_sugestao(id)` · `rejeitar_sugestao(id, comentario)` | aplica o estado aprovado ou registra a saída da fila; rejeitar exige comentário; auditoria |
| `avancar_dia(dias)` · `fotografar_fila()` | avança o relógio da simulação e guarda uma **foto da fila por dia** |
| `datas_com_foto()` | os dias navegáveis da linha do tempo |
| `consultar_fila(data, limite, offset)` | fila oficial (ou foto de um dia passado), **paginada**, com o resumo do dia |
| `consultar_paciente(sid)` | dados, achados com evidência, histórico de posição, sugestões |
| `consultar_decisao_compartilhada(sid)` | motor secundário com os dados recebidos até hoje |
| `consultar_sugestao(id)` · `listar_sugestoes(status, limite, offset, criada_em)` | as pendentes vêm com prévia de posição, comparação e explicação |
| `listar_alertas(tipo, limite, offset)` | HbA1c, perda de contato, dados insuficientes, sem ASA, crítico, prazo estourado |
| `exportar_fila_priorizada()` | CSV `solicitacao_id,posicao,justificativa` |
| `configurar_simulacao(auto_aprovar)` | liga/desliga a aprovação automática |

**Resumo do dia** (vem junto da fila): pacientes na fila, **saltos** (mudança de 5 posições ou mais
desde o dia anterior), fora do prazo e críticos, mais a lista dos maiores saltos.

**Cache da fila:** a fila ordenada fica em cache e é invalidada a cada escrita (recebimento, aprovação,
rejeição, avanço de dia), para o front poder paginar sem reordenar 900 pacientes a cada página.

## As regras

| # | Regra | Como está implementada |
|---|---|---|
| 1 | Paciente novo entra com classe **provisória** + `CLASSIFICACAO_INICIAL` | Estado salvo com `provisorio=True`; ele já aparece na fila enquanto o regulador não decide |
| 2 | **Só achado novo gera sugestão**; o tempo passando não | Decisor recebe só os achados do gatilho; enquanto a classe é provisória, nova classificação só se houver achado clínico (não alerta) **e** o resultado mudar |
| 3 | Sugestão pendente é **substituída** por evento novo do mesmo paciente | Substitui só pendentes de *mudança de classe*, e só quando o evento gera outra mudança de classe. `REMOVER` e alertas pendentes nunca são apagados |
| 4 | Evento repetido é ignorado; evento de quem saiu também | Pelo `evento_id`; evento de solicitação desconhecida ou fora da fila fica registrado na auditoria como `evento_ignorado` |
| 5 | **Toda saída tem justificativa** | Aprovar `REMOVER` grava o motivo — `desistencia`, `outro_servico` ou `duplicata` — e fecha as outras pendentes do paciente |
| 6 | **Duplicata**: mesmo paciente + procedimento já ativo | Sugestão `REMOVER` "Duplicata de SOL-X"; sai a solicitação mais nova |
| 7 | **Rejeitar exige comentário**; tudo vai para a auditoria | Erro `ComentarioObrigatorio`; autor `regulador` (ou `simulacao` na aprovação automática) |
| 8 | Aprovação automática (flag da simulação) | O próprio serviço aprova o que gerou |
| 9 | Alertas não mexem na ordem | Aprovar um alerta só registra ciência |
| 10 | Foto diária da fila | Cada dia avançado guarda uma foto; o avanço rápido guarda só a do último dia |
| 11 | Observações chegam como evento `observacao` | A extração trata; para o serviço é um evento como outro qualquer |

## Trava da regra de ouro e "sem urgência"

Quem julga a regra de ouro é o verificador oficial. Por isso `servico/regras.py::sem_urgencia`
reproduz **exatamente** o critério dele: CID não oncológico, dor ≤ 3, limitação nenhuma/leve, CID fora da
lista de urgência, sem termo de alarme na justificativa e sem evento de piora (PS, internação, biópsia
positiva, progressão, reavaliação com piora).

Só contam **eventos tipados e regras** — achados de LLM e de observação ficam de fora. Se contassem, um
paciente poderia deixar de ser "sem urgência" para nós e continuar sendo para o verificador, e a trava
deixaria de proteger o oncológico.

## Justificativa para o regulador

Cada sugestão tem dois textos (`infra/redator.py`):

| Texto | Quando é gerado | Como |
|---|---|---|
| `justificativa` | ao criar a sugestão | sempre o template determinístico do motor (a simulação cria milhares de sugestões) |
| `explicacao` | quando a sugestão pendente é exibida | "por que mudou" + "por que fica nessa posição", em até 2 frases |

A `explicacao` pode ser **redigida por LLM** (DeepSeek, com `ORDO_REDATOR=llm` e `DEEPSEEK_API_KEY`).
O LLM só recebe os fatos estruturados da sugestão e só pode citar referências (SOL-…, EVT-…) que estão
neles; se inventar uma, se a chamada falhar ou se não houver chave, volta ao template curto. O texto fica
em cache por sugestão.

## Simulador

`servico/simulador.py` faz o papel do sistema externo na demonstração (só com `SIMULADOR=1`). Para cada
dia avançado, ele busca as chegadas daquele dia em `infra/fonte_dataset.py` e chama **os mesmos casos de
uso** da integração real.

Regras das chegadas (as mesmas de `scripts/replay_servico.py`):

- a solicitação chega na data de entrada, **sem** `observacoes`;
- evento anterior à entrada fica guardado e chega no dia da entrada;
- a observação vira evento `observacao` junto do último evento do paciente (sem eventos: no último dia);
- dentro do dia: solicitações → eventos → observações;
- os achados de LLM (`extracoes_llm`) vão junto, como `resposta_llm`.

Modos de avanço: **passo** (dia a dia, com foto, respeitando a aprovação automática) e **rápido** (liga a
aprovação automática, não fotografa os dias intermediários e restaura a configuração no fim).

## Relógio da simulação

O "dia zero" é a **data de entrada mais antiga recebida**. A data e a flag de aprovação automática
ficam persistidas no banco (tabela `simulacao`), então sobrevivem a reinícios da API.

## Erros

| Erro | Quando | HTTP |
|---|---|---|
| `NaoEncontrado` | solicitação, sugestão ou foto inexistente | 404 |
| `TransicaoInvalida` | decidir o que não está pendente; voltar no tempo; intervalo de histórico grande demais | 409 |
| `ComentarioObrigatorio` | rejeitar sem comentário | 422 |
