# Serviço e Regras de Negócio

Código: `backend/servico/casos_uso.py` (classe `ServicoFila`) · Contratos: `backend/servico/portas.py`

O serviço é **dono das regras de negócio**. Ele chama a extração e o motor, e persiste tudo pelas
**portas** — nunca importa a infra. Cada caso de uso roda em uma **unidade de trabalho**: commit
explícito no fim, rollback se der erro.

## Casos de uso

| Método | O que faz |
|---|---|
| `receber_solicitacao(dados, resposta_llm=None)` | salva → extrai → calcula risco → avalia → classe **provisória** → sugere classificação inicial → checa duplicata → aprova sozinho se a simulação mandar |
| `receber_evento(dados, resposta_llm=None)` | idempotente → extrai → avalia com os achados até hoje → decide **só com os achados novos** → substitui pendente |
| `aprovar_sugestao(id)` | aplica o estado aprovado ou registra a saída da fila; auditoria |
| `rejeitar_sugestao(id, comentario)` | comentário obrigatório; auditoria |
| `avancar_dia(dias=1)` | avança o relógio da simulação e guarda uma **foto da fila por dia** |
| `consultar_fila(data=None)` | fila oficial ordenada (ou a foto de um dia passado) |
| `consultar_paciente(sid)` | dados, achados com evidência, histórico de posição, sugestões |
| `listar_sugestoes(status)` | com prévia de posição de → para, calculada na hora |
| `listar_alertas()` | HbA1c, perda de contato, dados insuficientes, sem ASA, crítico, prazo estourado |
| `exportar_fila_priorizada()` | CSV `solicitacao_id,posicao,justificativa` |
| `configurar_simulacao(auto_aprovar)` | liga/desliga a aprovação automática |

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
| 10 | Foto diária da fila | `avancar_dia(n)` guarda uma foto para cada dia avançado |
| 11 | Observações chegam como evento `observacao` | A extração trata; para o serviço é um evento como outro qualquer |

## Relógio da simulação

O "dia zero" é a **data de entrada mais antiga recebida**. A data e a flag de aprovação automática
ficam persistidas no banco (tabela `simulacao`), então sobrevivem a reinícios da API.

## Erros

| Erro | Quando | HTTP |
|---|---|---|
| `NaoEncontrado` | solicitação, sugestão ou foto inexistente | 404 |
| `TransicaoInvalida` | aprovar/rejeitar o que não está pendente | 409 |
| `ComentarioObrigatorio` | rejeitar sem comentário | 422 |
