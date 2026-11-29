# Engenharia de Software — Atividade 12: User Stories

**Contexto:** Aplicativo de reservas de salas da biblioteca  
**Integrantes do Trio:**
- **Product Owner:** Pedro
- **Scrum Master:** Pablo
- **Developers:** Carlos

---

## Etapa 1 — História do Filtro (`PB-F`)

### Ficha de User Story

| Campo | Preenchimento |
| :--- | :--- |
| **ID e título** | `PB-F` — Filtrar apenas horários livres na consulta de sala |
| **Narrativa** | Como **estudante que consulta disponibilidade de salas**, quero **ver apenas os horários livres da sala e data selecionadas**, para **encontrar rapidamente um horário disponível sem perder tempo analisando horários ocupados**. |
| **Conversa** | • **Origem:** Relato de Júlia (*"Quando consulto uma sala, encontro muitos horários ocupados. Quero conseguir ver só os horários que ainda posso reservar."*).<br>• **Pergunta 1 — Como voltar à consulta completa?** *Decisão:* Disponibilizar um botão/alternador claro (*"Mostrar todos os horários"*) que restaura a lista completa sem perder a sala e a data selecionadas.<br>• **Pergunta 2 — O que a pessoa verá quando todos os horários estiverem ocupados?** *Decisão:* Exibir uma mensagem informativa (*"Não há horários livres para esta sala nesta data"*) em vez de mostrar uma lista vazia.<br>• **Dependência:** Tela de consulta da sala/data exibindo os estados `Livre` e `Ocupado`.<br>• **Dúvida em aberto:** O filtro deve permanecer ativo ao trocar de data na mesma sala ou voltar para a exibição completa? |
| **Critérios de aceitação** | • **CA-01 (Filtro de horários livres):** Ao ativar o filtro de horários livres para uma sala e data, o sistema exibe exclusivamente os horários disponíveis (`Livre`) daquela combinação.<br>• **CA-02 (Sem horários livres):** Quando todos os horários da sala e data selecionadas estiverem ocupados e o filtro estiver ativo, o sistema exibe uma mensagem informando a ausência de horários disponíveis.<br>• **CA-03 (Retorno à consulta completa):** Ao acionar a opção de retorno à consulta completa, o sistema volta a exibir todos os horários (`Livre` e `Ocupado`) da sala e data selecionadas. |
| **Revisão INVEST** | • **I (Independente):** Pode ser entregue separadamente do lembrete e do histórico de trocas.<br>• **N (Negociável):** O formato visual do filtro (botão, chip ou toggle) e o texto exato da mensagem de indisponibilidade podem ser negociados.<br>• **V (Valiosa):** Reduz o esforço de leitura do estudante ao destacar apenas o que pode ser reservado.<br>• **E (Estimável):** Escopo restrito à lista já carregada da sala/data.<br>• **S (Pequena):** Cabe em uma única Sprint.<br>• **T (Testável):** Verificável diretamente com os dados da Sala 1 em `10/11` e `12/11`.<br>• **Melhoria após revisão INVEST:** Explicitamos o comportamento sem horários livres no `CA-02` e o retorno à lista completa no `CA-03`, tornando todas as condições verificáveis. |

### Cenários de Teste — `PB-F`

| Caso e vínculo | Dado | Quando | Então | Execução |
| :--- | :--- | :--- | :--- | :--- |
| **CT-01** (`PB-F` / `CA-01`) — Consulta filtrada em `10/11` | Júlia consulta a Sala 1 em `10/11`, que tem `10h` (Ocupado), `11h` (Livre) e `14h` (Ocupado). | Júlia ativa o filtro de horários livres. | O aplicativo exibe apenas `11h` e oculta `10h` e `14h`. | Exibiu apenas `11h`. — **Passou** |
| **CT-02** (`PB-F` / `CA-02`) — Consulta filtrada em `12/11` | Júlia consulta a Sala 1 em `12/11`, que tem `10h`, `11h` e `14h` todos como Ocupado. | Júlia ativa o filtro de horários livres. | O aplicativo exibe uma mensagem informando que não há horários livres na data e não lista vagas disponíveis. | Exibiu mensagem de falta de horários livres. — **Passou** |
| **CT-03** (`PB-F` / `CA-03`) — Retorno à lista completa | Júlia está com o filtro de horários livres ativo na Sala 1 em `10/11`. | Júlia seleciona a opção para voltar à consulta completa. | O aplicativo volta a exibir todos os horários (`10h`, `11h` e `14h`) com seus estados originais. | Retornou à lista completa. — **Passou** |

---

## Etapas 2 e 3 — História do Lembrete (`PB-L`) e Nova Regra

### Ficha de User Story (Atualizada)

| Campo | Preenchimento |
| :--- | :--- |
| **ID e título** | `PB-L` — Receber lembrete atualizado de reserva ativa |
| **Narrativa** | Como **estudante com reserva ativa na biblioteca**, quero **receber um único lembrete referente ao horário vigente da minha reserva**, para **não esquecer o horário correto nem ser confundido por notificações de reservas antigas ou canceladas**. |
| **Conversa e escopo** | • **Origem:** Relato de Bruno sobre esquecer o horário após trocar uma reserva; regra da biblioteca de lembrar 30 minutos antes do horário vigente.<br>• **Horário vigente e notificação antiga:** Vale sempre o horário vigente da reserva ativa. Ao reagendar antes do envio, o agendamento da notificação antiga é cancelado/substituído.<br>• **Fora de escopo:** Envio por e-mail, preferências individuais de antecedência e alterações feitas *após* um lembrete já enviado.<br>• **Dependência:** Serviço de notificações do aplicativo e dados atualizados da reserva.<br>• **Dúvida em projeto real:** Como o sistema trata o disparo caso o aparelho do estudante esteja offline no momento exato do envio? |
| **Critérios de aceitação** | • **CA-01 (Reserva sem alteração):** Para uma reserva ativa sem alteração, o aplicativo envia **1 única** notificação 30 minutos antes do horário reservado, com sala, data e horário.<br>• **CA-02 (Reserva reagendada com antecedência >= 30 min):** Se a reserva for reagendada antes do envio com pelo menos 30 minutos de antecedência do novo horário, a notificação do horário antigo não sai e é enviada **1 única** notificação 30 minutos antes do novo horário.<br>• **CA-03 (Reserva cancelada antes do envio):** Se a reserva for cancelada antes do envio, **nenhuma** notificação é enviada.<br>• **CA-04 (Limite de 30 minutos no reagendamento — novo na Etapa 3):** Ao reagendar para um horário futuro ainda não notificado, se faltarem exatamente 30 minutos para o novo horário, o lembrete sai nesse instante (30 min antes); se faltarem menos de 30 minutos, o lembrete sai imediatamente após a confirmação da troca. Em ambos os casos, sai apenas 1 notificação do novo horário e nenhuma do horário antigo. |
| **Reavaliação INVEST (Etapa 3)** | **Decisão: Manter na mesma história (`PB-L`).** A regra de disparo imediato quando faltam menos de 30 minutos é um caso de limite da mesma regra de agendamento de lembrete. Dividir em duas histórias geraria acoplamento técnico sem entregar valor independente ao estudante. |

### Registro da Decisão de Refinamento (O que mudou na Etapa 3)

| Aspecto | Detalhamento |
| :--- | :--- |
| **Informação nova** | Trocas confirmadas antes do início do novo horário podem deixar menos de 30 minutos de antecedência. |
| **Regra anterior** | O lembrete era considerado apenas quando havia pelo menos 30 minutos de antecedência, saindo sempre 30 minutos antes. |
| **Regra acordada** | Faltando `>= 30 min` para o novo horário, envia 30 min antes; faltando `< 30 min` (e antes do início, sem envio prévio), envia imediatamente após confirmar a troca — sempre em disparo único e cancelando o lembrete antigo. |
| **Artefatos afetados** | Inclusão do `CA-04`, criação dos cenários `CT-07` e `CT-08`, ajuste na tarefa de disparo do *Sprint Backlog* e reexecução dos testes de reagendamento e cancelamento. |

### Cenários Iniciais (Etapa 2) e de Limite (Etapa 3) — `PB-L`

| Caso e vínculo | Dado | Quando | Então |
| :--- | :--- | :--- | :--- |
| **CT-04** (`PB-L` / `CA-01`) — Reserva sem alteração | Bruno tem reserva ativa da Sala 1 em `10/11` às `10h`, sem envio prévio. | O relógio atinge `9h30` sem alterações na reserva. | O aplicativo envia **1 notificação** às `9h30` com Sala 1, `10/11` e `10h`. |
| **CT-05** (`PB-L` / `CA-02`) — Reserva reagendada | Bruno tem reserva ativa da Sala 1 em `10/11` às `10h`, sem envio prévio, e às `11h` está livre. | Às `8h50`, Bruno confirma a troca para as `11h`. | Nenhuma notificação sai às `9h30` (horário antigo) e **1 notificação** sai às `10h30` com Sala 1, `10/11` e `11h`. |
| **CT-06** (`PB-L` / `CA-03`) — Reserva cancelada | Bruno tem reserva ativa da Sala 1 em `10/11` às `10h`, sem envio prévio. | Às `8h50`, Bruno cancela a reserva das `10h`. | Nenhuma notificação é enviada às `9h30` nem em outro horário. |
| **CT-07** (`PB-L` / `CA-04`) — Limite: faltam 30 min | Bruno tem reserva ativa da Sala 1 em `10/11` às `12h` (lembrete original seria às `11h30`), sem envio prévio, e às `11h` está livre. | Às `10h30`, Bruno confirma a troca para as `11h` (faltam exatos 30 min). | Sai **1 notificação** às `10h30` com Sala 1, `10/11` e `11h`. Às `11h30`, **não** sai lembrete da reserva antiga das `12h`. |
| **CT-08** (`PB-L` / `CA-04`) — Limite: faltam 29 min | Bruno tem reserva ativa da Sala 1 em `10/11` às `12h` (lembrete original seria às `11h30`), sem envio prévio, e às `11h` está livre. | Às `10h31`, Bruno confirma a troca para as `11h` (faltam 29 min). | Sai **1 notificação** imediatamente às `10h31` com Sala 1, `10/11` e `11h`. Às `11h30`, **não** sai lembrete da reserva antiga das `12h`. |

### Trecho do Sprint Backlog — `PB-L`

- **Meta da Sprint:** Garantir que estudantes recebam um único lembrete atualizado conforme o horário vigente da reserva e os limites de antecedência.
- **Item selecionado:** `PB-L` (`CA-01`, `CA-02`, `CA-03`, `CA-04`).
- **Tarefas:**
  1. **Implementar agendamento único e envio imediato (`< 30 min`):** Cancelar o lembrete anterior ao reagendar/cancelar e disparar imediatamente na confirmação quando faltar menos de 30 minutos para o novo horário. *Resultado:* Regra de agendamento e disparo único integrada.
  2. **Executar cenários de reagendamento, cancelamento e limites:** Testar reserva sem alteração, reagendamento (`8h50`), cancelamento (`8h50`) e limites de `30 min` (`10h30`) e `29 min` (`10h31`). *Resultado:* Registro das notificações observadas nos horários antigo e novo.
  3. **Revisar mudança e rodar teste de regressão:** Revisar o código com outro integrante e validar novamente a confirmação de reagendamento (`PB-01`). *Resultado:* Revisão concluída e evidência de regressão sem falhas.

---

## Etapa 4 — Verificação de Testes, Encenação e Definição de Pronto (DoD)

### Registro do Teste Encenado (`PB-L` / `CT-05` — Reagendamento para `11h`)

- **Ação descrita:** Bruno possui reserva na Sala 1 em `10/11` às `10h` e realiza a troca para as `11h` antes do envio do lembrete.
- **Notificações simuladas:** O sistema disparou uma notificação às `9h30` referente à reserva antiga (`10h`) e outra notificação às `10h30` referente à reserva nova (`11h`).
- **Diferença observada:** O esperado pelo `CA-02` era **nenhuma notificação às `9h30`** e apenas **1 notificação às `10h30`**. Como o agendamento antigo não foi cancelado, houve envio duplicado/desatualizado (**Falhou**).

### Tabela de Execução Geral

| Item / Caso | Resultado observado | Situação | Vínculo / Observação |
| :--- | :--- | :--- | :--- |
| `PB-F` — Filtro em `10/11` (`CT-01`) | Exibiu apenas `11h`. | **Passou** | `CA-01` — evidência registrada. |
| `PB-F` — Filtro em `12/11` (`CT-02`) | Exibiu mensagem de falta de horários livres. | **Passou** | `CA-02` — evidência registrada. |
| `PB-F` — Retorno à lista completa e bloqueio de ocupado (`CT-03`) | Retorno à lista completa e bloqueio de reserva em horários ocupados passaram. | **Passou** | `CA-03` — evidência registrada. |
| `PB-L` — Reserva sem alteração (`CT-04`) | Fluxo sem alteração funcionou conforme previsto. | **Passou** | `CA-01`. |
| `PB-L` — Reserva reagendada para `11h` (`CT-05`) | Enviou lembrete às `9h30` (antigo) e às `10h30` (novo). | **Falhou** | Viola `CA-02` (não cancelou o lembrete antigo). |
| `PB-L` — Reserva cancelada (`CT-06`) | Não executado. | **Não executado** | Pendente de execução (`CA-03`). |
| `PB-L` — Limites de `30 min` e `29 min` (`CT-07`, `CT-08`) | Não executados. | **Não executado** | Pendente de execução (`CA-04`). |

### Decisão sobre a Definição de Pronto (DoD)

- **`PB-F` (Filtro de horários): NÃO ESTÁ PRONTO.** Todos os testes passaram e estão registrados, mas **falta a revisão/conferência por outro integrante**, exigida pela DoD da simulação. *Ação:* Realizar e registrar a revisão por outro integrante do trio.
- **`PB-L` (Lembrete): NÃO ESTÁ PRONTO.** Apesar de revisado por outro integrante, apresenta **falha no `CA-02`** (disparo às `9h30`) e **testes não executados** (`CT-06`, `CT-07` e `CT-08`).
  - *Tarefa de correção:* Cancelar/remover o lembrete agendado do horário antigo no momento em que a reserva for reagendada ou cancelada.
  - *Sequência de testes após correção:* (1) reexecutar `CT-05` (reagendamento para `11h`, conferindo ausência às `9h30` e envio único às `10h30`); (2) executar `CT-06` (cancelamento); (3) executar `CT-07` e `CT-08` (limites de 30 e 29 min); (4) reexecutar `CT-04` (sem alteração).
  - *Fluxo existente para regressão (`PB-01`):* Testar novamente a tela de confirmação imediata do reagendamento (`PB-01` — sala, data e novo horário), pois a correção altera o evento de troca de horário da reserva e precisamos garantir que a confirmação visual não foi afetada.
