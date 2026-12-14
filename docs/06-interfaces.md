# 6. Interfaces e protótipos

| Tela/fluxo | Objetivo e requisitos de interface (`RI`) | Requisitos atendidos | Link/arquivo | Estado da validação |
|---|---|---|---|---|
| UI-001 — Listagem e calendário de eventos | **`RI-009`:** Listar publicamente os eventos aprovados em ordem cronológica (`UTC-3`), mostrando título, data e horário, local e grupo organizador. Oferecer também visualização em calendário. | RF-001, RNF-001, RNF-003, RNF-004, RN-001, RN-007 | [Vitrine](evidencias/02-home.png) · [Calendário](evidencias/05-calendar.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Validado em baixa fidelidade (`VAL-002`) e em alta fidelidade (`VAL-004`: 5/5 discentes sem auxílio) |
| UI-002 — Busca e filtros | **`RI-010`:** Permitir buscar por nome e filtrar de forma combinada por categoria/tipo, grupo organizador e data. | RF-002, RNF-003, RNF-004 | [Busca e filtros](evidencias/02-home.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Validado em baixa fidelidade (`VAL-002`) e em alta fidelidade (`VAL-004`: 5/5 discentes sem auxílio) |
| UI-003 — Detalhes do evento | **`RI-011`:** Exibir título, descrição completa, categoria, data e horário de início e término (`UTC-3`), local (físico ou link da sala virtual), grupo responsável, status, informações adicionais, link de inscrição (quando houver) e contador público de interessados (com visão nominal restrita aos gestores do grupo responsável, `DEC-006`).<br>**`RI-012`:** Botão "Tenho interesse" visível, indicando estado atual (marcado ou não) e permitindo desfazer; desabilitado ou oculto em eventos encerrados/cancelados.<br>**`RI-013`:** Link de inscrição como botão de destaque que abre plataforma externa `HTTPS` em nova aba com aviso explícito de saída do Aquário; se não houver link, botão oculto ou exibindo "Sem inscrição externa". | RF-003, RF-006, RF-007, RNF-001, RNF-002, RNF-003, RNF-007, RN-004, RN-007 | [Detalhes do evento](evidencias/03-detail.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Validado em baixa fidelidade (`VAL-002`) e em alta fidelidade (`VAL-004`: 5/5 discentes sem auxílio) |
| UI-004 — Formulário de proposta | **`RI-014`:** Campos obrigatórios: título, descrição, categoria, data e horário de início, data e horário de término (`UTC-3`), local (endereço físico ou link de sala virtual) e grupo responsável (listando apenas grupos com gestor ativo, `RN-002`). Campos opcionais: informações adicionais e link de inscrição externo.<br>**`RI-015`:** Validar datas (sem datas passadas e término posterior ao início), limite de 5 propostas pendentes (`RN-008`) e protocolo `https://` do link externo, permitindo revisar os dados antes do envio. | RF-004, RNF-001, RNF-003, RNF-007, RN-001, RN-002, RN-008 | [Nova proposta](evidencias/04-event-form.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Validado em baixa fidelidade (`VAL-002`) e em alta fidelidade (`VAL-004`: 5/5 discentes sem auxílio) |
| UI-005 — Minhas propostas | **`RI-016`:** Mostrar as propostas do usuário autenticado com o status de cada uma (`Pendente de Validação`, `Aprovado`, `Rejeitado`, `Cancelado`, `Encerrado`) e, se `Rejeitado` (estado final), exibir a justificativa em modo leitura sem reenvio (`DEC-002`). | RF-015, RF-004, RF-005, RF-011, RF-012, RNF-001, RNF-003, RN-007, RN-008 | [Meus eventos](evidencias/06-mine.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Requisitos revisados (`VAL-001`, `VAL-003`) e tela validada em alta fidelidade (`VAL-004`: 5/5 discentes sem auxílio) |
| UI-006 — Painel de moderação | **`RI-017`:** Visível apenas para gestores vinculados ao grupo. Lista propostas pendentes do seu grupo com dados completos e botões "Aprovar" e "Rejeitar" (além de acesso aos interessados dos eventos aprovados do seu grupo).<br>**`RI-018`:** A rejeição exige justificativa obrigatória; a aprovação pede confirmação antes de publicar o evento. | RF-005, RF-006, RNF-001, RNF-002, RNF-003, RN-001, RN-003 | [Moderação](evidencias/07-moderation.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Validado em baixa fidelidade (`VAL-002`) e em alta fidelidade (`VAL-004`: 5/5 discentes sem auxílio) |
| UI-007 — Preferências de notificação | **`RI-019`:** Permitir ativar ou desativar separadamente os avisos de "novos eventos" e "lembretes de eventos de interesse". Opções desativadas por padrão, com texto de consentimento (LGPD) e o e-mail institucional que receberá as mensagens. | RF-008, RNF-001, RNF-003, RN-005 | [Notificações](evidencias/09-preferences.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Requisitos revisados (`VAL-001`, `VAL-003`) e tela validada em alta fidelidade (`VAL-004`: 5/5 discentes sem auxílio) |
| UI-008 — E-mails de notificação | **`RI-020`:** Assunto claro, resumo do evento (nome, data `UTC-3`, local), link direto para a página do evento e opção de cancelar o recebimento. | RF-009, RF-010 (e notificações de RF-005, RF-011, RF-012), RNF-005, RN-005 | [Preferências / E-mail](evidencias/09-preferences.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Requisitos revisados (`VAL-001`, `VAL-003`); disparo SMTP pendente de backend |
| UI-009 — Estados vazios e erros | **`RI-021`:** Telas sem conteúdo (nenhum evento, nenhum resultado de busca, nenhuma proposta pendente) devem exibir mensagem explicativa; falhas devem exibir mensagem amigável. | RNF-003 (transversal) | [Vitrine](evidencias/02-home.png) · [Formulário](evidencias/04-event-form.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Requisitos revisados (`VAL-001`, `VAL-003`); estado vazio do calendário corrigido após o `VAL-004` (`INC-015`, `MUD-006`) |
| UI-010 — Eventos encerrados | **`RI-022`:** Seção ou filtro público de eventos encerrados, em modo de consulta para histórico, sem botão ativo de interesse. | RF-013, RF-002, RNF-001, RNF-003, RNF-004, RN-007 | [Aba Encerrados](evidencias/02-home.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Validado em baixa fidelidade (`VAL-002`); tela em alta fidelidade fora do roteiro `T1`–`T5` do `VAL-004` |
| UI-011 — Administração de grupos | **`RI-023`:** Tela para cadastrar grupos e organizações e vincular ou desvincular gestores, visível apenas para administradores ou coordenadores. | RF-014, RNF-001, RNF-002, RNF-003, RN-002 | [Grupos e gestores](evidencias/08-groups.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Requisitos revisados (`VAL-001`, `VAL-003`); tela em alta fidelidade fora do roteiro `T1`–`T5` do `VAL-004` |
| UI-012 — Edição de evento | **`RI-024`:** Formulário de edição com aviso explícito de que **qualquer edição feita pelo autor** em evento já aprovado fará o evento voltar ao status `Pendente de Validação` e ficar oculto da vitrine até nova aprovação (`DEC-003`). | RF-011, RNF-001, RNF-002, RNF-003, RNF-007, RN-003, RN-006, RN-008 | [Ação Editar](evidencias/03-detail.png) · [Formulário](evidencias/04-event-form.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Revisado em `VAL-001`/`VAL-002`/`VAL-003` (`DEC-003`); tela em alta fidelidade fora do roteiro `T1`–`T5` do `VAL-004` |
| UI-013 — Cancelamento de evento | **`RI-025`:** Botão "Cancelar evento" com confirmação, visível apenas para gestores do grupo (ou para o autor, exclusivamente enquanto a proposta estiver `Pendente de Validação`). Deve informar que os interessados serão notificados. | RF-012, RNF-001, RNF-002, RNF-003, RN-003, RN-004 | [Ação Cancelar](evidencias/03-detail.png) · [Frontend](https://github.com/Marquison/frontend-cardume.git) | Requisitos revisados (`VAL-001`, `VAL-003`); tela em alta fidelidade fora do roteiro `T1`–`T5` do `VAL-004` |

## Diretrizes (Requisitos Gerais de Interface — `RI-001` a `RI-008`)
- **`RI-001` (Identidade visual):** A interface deve seguir a identidade visual e os padrões de navegação do Aquário UFPB, de modo que o Cardume pareça parte da mesma plataforma.
- **`RI-002` (Navegação):** O Cardume deve ser acessível pelo menu principal do Aquário.
- **`RI-003` (Responsividade / Dispositivos):** A interface deve ser responsiva e utilizável em desktop e celular (`360px` a `1920px`).
- **`RI-004` (Sessão autenticada):** As telas autenticadas devem reaproveitar a sessão institucional do Aquário (e-mail acadêmico), sem exigir novo login, mantendo consulta pública sem login nas telas de vitrine, detalhes e histórico (`DEC-001`).
- **`RI-005` (Feedback visual):** Toda ação (enviar proposta, aprovar, rejeitar, marcar interesse, editar, cancelar, salvar preferências) deve dar retorno visual claro de sucesso ou erro.
- **`RI-006` (Validação de formulários e mensagens de erro):** Campos obrigatórios devem ser identificados e validados com mensagens de erro objetivas, no próprio campo.
- **`RI-007` (Acessibilidade):** A interface deve seguir boas práticas de acessibilidade WCAG 2.1 AA: contraste adequado (≥ 4,5:1), navegação completa por teclado, textos alternativos e rótulos semânticos nos campos (`RNF-003`).
- **`RI-008` (Consistência terminológica e temporal):** Os termos e estados devem ser consistentes em todas as telas ("Tenho interesse", "Proposta", `Pendente de Validação`, `Aprovado`, `Rejeitado`, `Cancelado`, `Encerrado`) e todos os horários exibidos no fuso `America/Fortaleza (UTC-3)`.
- **Privacidade (LGPD):** Consentimento explícito opt-in em dois controles independentes desativados por padrão (`RI-019` / `RN-005`), exposição pública apenas da contagem numérica de interessados (com lista restrita aos gestores do grupo, `DEC-006`) e aviso explícito antes de redirecionar para domínios externos `HTTPS` (`RI-013` / `RNF-007`).

## Lacunas e divergências
- **Divergências de interface resolvidas na consolidação:**
  - `RI-009` (calendário) foi incorporado ao `RF-001` (`DEC-004`);
  - `RI-016` ("Minhas Propostas") ganhou requisito funcional dedicado `RF-015` (`DEC-007`);
  - `RI-019` (dois controles separados) foi alinhado ao `RF-008` (`DEC-007`);
  - `RI-015` (URLs seguras) foi alinhado ao `RNF-007` exigindo exclusivamente `HTTPS` (`DEC-008`);
  - `RI-024` foi ajustado para refletir que qualquer edição do autor pós-aprovação exige revalidação (`DEC-003`).
- **Referência de protótipos e validação:** protótipo navegável em [repositório frontend Cardume](https://github.com/Marquison/frontend-cardume.git) com capturas individuais anexadas abaixo (`evidencias/01-login.png` a `09-preferences.png`) e wireframe inicial (`evidencias/prototipo_baixa_fidelidade.png`). A validação de baixa fidelidade (`VAL-002`) e as revisões técnicas (`VAL-001`, `VAL-003`) estão registradas em [07-validacao.md](07-validacao.md), assim como o teste de tarefas no protótipo de alta fidelidade com 5 discentes do CI (`VAL-004`, 14/12/2026, registro em [evidencias/VAL-004-sessoes.md](evidencias/VAL-004-sessoes.md)). A captura `01-login.png` foi atualizada para mostrar o perfil Visitante (consulta sem login, `DEC-001`).

## Capturas do protótipo (frontend)

### Seleção de perfil (demonstração)
![Seleção de perfil](evidencias/01-login.png)

### Vitrine de eventos, busca e filtros (`UI-001`, `UI-002`, `UI-010`)
![Vitrine de eventos](evidencias/02-home.png)

### Detalhes do evento, inscrição, edição e cancelamento (`UI-003`, `UI-012`, `UI-013`)
![Detalhes do evento](evidencias/03-detail.png)

### Formulário de proposta (`UI-004`, `UI-012`)
![Formulário de proposta](evidencias/04-event-form.png)

### Calendário de eventos (`UI-001`)
![Calendário de eventos](evidencias/05-calendar.png)

### Minhas propostas e eventos com interesse (`UI-005`)
![Minhas propostas](evidencias/06-mine.png)

### Painel de moderação (`UI-006`)
![Painel de moderação](evidencias/07-moderation.png)

### Administração de grupos e gestores (`UI-011`)
![Grupos e gestores](evidencias/08-groups.png)

### Preferências de notificação (`UI-007`, `UI-008`)
![Preferências de notificação](evidencias/09-preferences.png)

## Protótipo de baixa fidelidade

![Protótipo de baixa fidelidade](evidencias/prototipo_baixa_fidelidade.png)

> Não adicionar dados reais identificáveis em capturas de tela ou links públicos.
