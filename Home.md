# OrdoVitae

**Priorização inteligente da fila cirúrgica do SUS.** Projeto da equipe **Bagre** para o Desafio 1 da
9ª Hackatona de Engenharia de Software (Fin-x · PUCRS · Hospital São Lucas):

> Quem deve operar primeiro — e como você defende essa resposta?

Hoje a fila é ordenada pela data de entrada e por uma prioridade manual (alta/média/baixa) que quase
nunca é revista. O OrdoVitae lê o que acontece com cada paciente enquanto ele espera (biópsias,
idas ao pronto-socorro, internações, textos do médico e da regulação), **propõe** mudanças de
prioridade com a evidência citada, e deixa a **decisão final com o médico regulador**.

## Em uma frase por camada

| Camada | O que faz |
|---|---|
| **Extração** | Transforma dado bruto (solicitação, evento, texto livre) em *achados* clínicos com evidência. |
| **Motor** | Transforma achados em classe SWALIS, score clínico, score de risco e uma sugestão para o regulador. |
| **Serviço** | Aplica as regras de negócio: classe provisória, aprovação, saídas da fila, histórico diário. |
| **API** | Expõe tudo por HTTP para o simulador (integração) e para o painel do regulador. |
| **Simulador** | Faz o papel do sistema externo na demo: injeta o dataset dia a dia pelos mesmos casos de uso. |
| **Front-end** | Painel do regulador: linha do tempo da fila, sugestões para aprovar/rejeitar e ficha do paciente. |
| **Decisão compartilhada** | Motor secundário que aponta adesão, preferências e barreiras do paciente. |

## Princípios

1. **A regra de ouro não se negocia:** nenhum paciente com CID de neoplasia maligna (`C*`) fica abaixo de
   um paciente sem urgência clínica. O motor garante isso com pisos de classe e uma trava final.
2. **O sistema propõe, o humano decide:** só o que o regulador aprova muda a fila oficial.
3. **Toda decisão é explicável:** cada sugestão cita o achado, a data e o trecho do texto que a sustenta.
4. **Dados ruins são tratados, não escondidos:** flags que mentem, duplicatas e textos livres são
   tratados explicitamente (ver [Dados e Qualidade](Dados-e-Qualidade)).

## Estado atual (24/10/2026)

| Parte | Situação |
|---|---|
| Extração por regras + LLM offline (DeepSeek, já executada sobre os 2.671 campos de texto) | ✅ |
| Motor de priorização (SWALIS + score clínico + risco) com justificativa comparativa | ✅ |
| Serviço, banco do sistema e API REST paginada | ✅ |
| Simulador do dataset (`SIMULADOR=1`) | ✅ |
| Motor secundário de decisão compartilhada, exposto na API | ✅ |
| Front-end integrado à API (sem dados mock) | ✅ |
| Replay do dataset inteiro + verificador oficial | ✅ `RESULTADO: OK` |

## Navegação

- **Contexto:** [O Desafio](O-Desafio) · [Dados e Qualidade](Dados-e-Qualidade)
- **Como funciona:** [Arquitetura](Arquitetura) · [Extração de Achados](Extração-de-Achados) ·
  [Motor de Priorização](Motor-de-Priorização) · [Decisão Compartilhada](Decisão-Compartilhada) ·
  [Serviço e Regras de Negócio](Serviço-e-Regras-de-Negócio)
- **Referência técnica:** [API](API) · [Banco de Dados](Banco-de-Dados) · [Front-end](Front-end)
- **Prática:** [Como Rodar](Como-Rodar) · [Testes e Validação](Testes-e-Validação)
- **Por quê:** [Decisões de Projeto](Decisões-de-Projeto) · [Time e Processo](Time-e-Processo)
