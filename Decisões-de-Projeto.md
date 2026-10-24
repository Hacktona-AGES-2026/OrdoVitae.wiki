# Decisões de Projeto

Cada decisão com o **porquê**. Os números vêm das spikes em `spikes/` e do replay sobre o dataset.

## Produto

**D1 · Usuário: o médico regulador. Momento: a cada evento novo.**
A fila é um fluxo, não uma foto: quando chega uma biópsia, uma ida ao PS ou um texto novo, o paciente é
reavaliado na hora. Agenda, preparo e cancelamento ficam fora (escopo do desafio).

**D2 · O sistema propõe, o humano decide.**
O motor gera **sugestões** (subir, descer, remover, alerta); só o que o regulador aprova muda a fila
oficial, que é uma função do estado aprovado. Rejeitar exige comentário. Tudo vai para a auditoria.

**D3 · Só achado novo gera sugestão.**
O tempo passando (decaimento, prazo) nunca gera cartão sozinho. Sem isso, o regulador receberia
sugestões de todos os pacientes todos os dias.

## Dados

**D4 · CID, nunca a flag. Prioridade manual ignorada.**
`flag_oncologico` contradiz o CID em 21 casos e 843 das 941 prioridades manuais nunca foram revistas.

**D5 · Observação chega como evento.**
Observações não têm data; se viessem junto da solicitação, o sistema "saberia o futuro" (ex.: a
desistência que só aconteceu meses depois). Elas chegam junto do último evento do paciente.

**D6 · Duplicata: sai a solicitação mais nova.**
Mesmo paciente + mesmo procedimento já ativo gera `REMOVER` "duplicata de SOL-X"; a original mantém a
posição e o tempo de espera.

## Motor

**D7 · Achado é a fronteira entre extração e motor.**
Só a extração lê texto; o motor é feito de funções puras sobre achados. Dá para testar o motor sem texto
e trocar a extração (regras, LLM) sem mexer no motor.

**D8 · LLM offline, com trecho literal, e a regra vence.**
O LLM roda fora do fluxo e só pode citar o que está escrito no texto; achado sem trecho literal é
descartado. Explicabilidade e segurança antes de cobertura.

**D9 · Mesmo fato conta uma vez.**
CID maligno + biópsia positiva somavam duas vezes e inflavam a A1 de 110 para 198 pacientes. Agora
achados do mesmo grupo contam pelo maior valor.

**D10 · Classe SWALIS como parâmetro do score, não como agrupamento — com pisos.**
Agrupar por classe impedia um paciente B que está piorando de passar um A2 estável. Sem o parâmetro de
classe, porém, 100 dos 177 oncológicos ficavam abaixo de pacientes sem urgência que só esperavam muito;
com o parâmetro (peso dobrado) e a espera ponderada pela classe, 4 — e a trava da regra de ouro cobre o
resto.

**D11 · Deterioração decai com meia-vida de 90 dias.**
Uma ida ao PS de ontem importa mais do que uma de dois anos atrás. A gravidade (CID, dor) não decai.

**D12 · Risco cirúrgico: ASA × risco do procedimento, multiplicando a 20%.**
Matriz baixo/médio/alto sugerida pelo médico da Fin-x. Multiplicar desloca menos a fila do que subtrair
(`spike_risco.py`). Sem ASA no cadastro, estima pelas comorbidades e avisa.

**D13 · HbA1c alta é alerta, não reordena.**
Glicemia descontrolada pode ser descuido do paciente ou falha do cuidado: o regulador precisa avaliar,
não o motor reordenar.

## Engenharia

**D14 · Portas e adaptadores, com teste de contrato.**
O serviço só conhece interfaces; a infra SQLAlchemy as implementa. Os testes do serviço rodam em memória,
e a mesma bateria de contrato roda contra memória e contra o SQLite para os dois se comportarem igual.

**D15 · Dois bancos: dataset e sistema.**
O sistema recebe os dados pela integração, como receberia de um sistema real, e não lê o banco do
dataset. A sugestão guarda a evidência inteira (JSON) para a auditoria não depender de joins.

**D16 · Decisão compartilhada em um motor separado.**
Adesão, preferências e barreiras do paciente são outra pergunta (o que conversar com ele), não a ordem
da fila — por isso um módulo isolado, sem tocar no motor principal.

**D17 · O simulador usa os mesmos casos de uso da integração real.**
Só a origem dos dados é simulada (`SIMULADOR=1` lê o dataset dia a dia). O que a demo mostra é o que o
sistema faria com dados chegando de verdade, e as rotas de simulação não existem sem a variável.

**D18 · API REST com coleções sempre paginadas.**
Decisões e simulação são `PATCH` sobre o recurso; integração devolve 201; nenhuma rota devolve a
coleção inteira. A fila não traz dados do paciente — a ficha é buscada só para o que está na tela.

**D19 · "Sem urgência" idêntico ao verificador oficial.**
A trava da regra de ouro usa exatamente o critério do verificador, só com dados brutos e eventos
tipados. Se usasse achados de LLM, um paciente poderia deixar de ser "sem urgência" para nós e continuar
sendo para o verificador — e a trava não protegeria o oncológico.

**D20 · LLM só redige; os fatos vêm do motor.**
A justificativa gravada é sempre o template determinístico. A explicação exibida ao regulador pode ser
redigida por LLM (DeepSeek), mas recebe só os fatos estruturados da sugestão, não pode citar referência
que não esteja neles e cai no template em qualquer falha. O cálculo da prioridade nunca passa por LLM.

**D21 · Justificativa comparativa.**
"Por que subiu" não basta para decidir: a sugestão também diz quantos pacientes ele ultrapassa e qual
parte do score faz a diferença com quem fica logo abaixo.

**D22 · Decisão compartilhada sem vazar o futuro.**
Na API, o motor secundário é calculado só com o que o sistema recebeu até o dia simulado.

## O que ficou de fora de propósito

- Agenda de sala, preparo pré-operatório e cancelamentos (fora do escopo do desafio).
- Chamada de LLM em tempo real no fluxo principal (D8).
- Uso de sexo, idade e município para priorizar.

## Pontos em aberto

- A penalidade de risco (D12) também se aplica a oncológicos, enquanto o FAQ do desafio diz que
  oncológicos não devem ser rebaixados — calibração a validar.
- Os pesos do motor são parâmetros do protótipo e precisam de validação clínica.
- O critério de "sem urgência clínica" vive em `servico/regras.py`; o lugar final é o motor.
- Os bancos SQLite são binários versionados no git: alterações em branches diferentes não se mesclam
  ([Banco de Dados](Banco-de-Dados)).
