# 6. Interfaces e protótipos

| Tela/fluxo | Objetivo e requisitos de interface (`RI`) | Requisitos atendidos | Link/arquivo | Estado da validação |
|---|---|---|---|---|
| UI-001 — Listagem e calendário de eventos | **`RI-009`:** Listar os eventos aprovados em ordem cronológica, mostrando título, data e horário, local e grupo organizador. Oferecer também uma visualização em calendário. | RF-001, RNF-003, RNF-004, RN-001 | [a preencher] | Pendente |
| UI-002 — Busca e filtros | **`RI-010`:** Permitir buscar por nome e filtrar por categoria/tipo, grupo organizador e data. | RF-002, RNF-003, RNF-004 | [a preencher] | Pendente |
| UI-003 — Detalhes do evento | **`RI-011`:** Exibir título, descrição completa, data e horário de início e término, local (físico ou link da sala virtual), grupo responsável, status do evento, informações adicionais, link de inscrição (quando houver) e contador de interessados.<br>**`RI-012`:** Botão "Tenho interesse" visível, indicando estado atual (marcado ou não) e permitindo desfazer; desabilitado ou oculto em eventos encerrados.<br>**`RI-013`:** Link de inscrição como botão de destaque que abre plataforma externa em nova aba com aviso explícito de saída do Aquário; se não houver link, botão oculto ou exibindo "Sem inscrição externa". | RF-003, RF-006, RF-007, RNF-003, RNF-007, RN-004, RN-007 | [a preencher] | Pendente |
| UI-004 — Formulário de proposta | **`RI-014`:** Campos obrigatórios: título, descrição, categoria, data e horário de início, data e horário de término, local (endereço físico ou link de sala virtual) e grupo responsável (seleção em lista). Campo opcional: link de inscrição externo.<br>**`RI-015`:** Validar formato das datas (sem datas passadas e término posterior ao início) e do link (apenas URLs válidas e seguras), permitindo revisar os dados antes do envio. | RF-004, RNF-001, RNF-003, RNF-007, RN-001, RN-002 | [a preencher] | Pendente |
| UI-005 — Minhas propostas | **`RI-016`:** Mostrar as propostas do usuário com o status de cada uma (pendente, aprovada, rejeitada, cancelada) e, se rejeitada, a justificativa. | RF-004, RF-005, RF-012, RNF-001, RNF-003 | [a preencher] | Pendente |
| UI-006 — Painel de moderação | **`RI-017`:** Visível apenas para gestores de grupos. Lista propostas pendentes do seu grupo com dados completos e botões "Aprovar" e "Rejeitar".<br>**`RI-018`:** A rejeição exige justificativa obrigatória; a aprovação pede confirmação antes de publicar o evento. | RF-005, RNF-001, RNF-002, RNF-003, RN-001, RN-003 | [a preencher] | Pendente |
| UI-007 — Preferências de notificação | **`RI-019`:** Permitir ativar ou desativar separadamente os avisos de "novos eventos" e "lembretes de eventos de interesse". Opções desativadas por padrão, com texto de consentimento (LGPD) e o e-mail institucional que receberá as mensagens. | RF-008, RNF-001, RNF-003, RN-005 | [a preencher] | Pendente |
| UI-008 — E-mails de notificação | **`RI-020`:** Assunto claro, resumo do evento (nome, data, local), link direto para a página do evento e opção de cancelar o recebimento. | RF-009, RF-010 (e notificações de RF-005, RF-011, RF-012), RNF-005, RN-005 | [a preencher] | Pendente |
| UI-009 — Estados vazios e erros | **`RI-021`:** Telas sem conteúdo (nenhum evento, nenhum resultado de busca, nenhuma proposta pendente) devem exibir mensagem explicativa; falhas devem exibir mensagem amigável. | RNF-003 (transversal) | [a preencher] | Pendente |
| UI-010 — Eventos encerrados | **`RI-022`:** Seção ou filtro de eventos encerrados, em modo de consulta para histórico, sem botão de interesse. | RF-013, RF-002, RNF-003, RNF-004, RN-007 | [a preencher] | Pendente |
| UI-011 — Administração de grupos | **`RI-023`:** Tela para cadastrar grupos e organizações e vincular ou desvincular gestores, visível apenas para administradores ou coordenadores. | RF-014, RNF-001, RNF-002, RNF-003, RN-002 | [a preencher] | Pendente |
| UI-012 — Edição de evento | **`RI-024`:** Formulário de edição com aviso de que alterar data, horário, local ou link de inscrição faz o evento voltar ao status "Pendente de Validação" quando a edição for feita pelo autor. | RF-011, RNF-001, RNF-002, RNF-003, RNF-007, RN-003, RN-006 | [a preencher] | Pendente |
| UI-013 — Cancelamento de evento | **`RI-025`:** Botão "Cancelar evento" com confirmação, visível apenas para gestores do grupo (ou para o autor, enquanto a proposta estiver pendente). Deve informar que os interessados serão notificados. | RF-012, RNF-001, RNF-002, RNF-003, RN-003 | [a preencher] | Pendente |

## Diretrizes (Requisitos Gerais de Interface — `RI-001` a `RI-008`)
- **`RI-001` (Identidade visual):** A interface deve seguir a identidade visual e os padrões de navegação do Aquário UFPB, de modo que o Cardume pareça parte da mesma plataforma.
- **`RI-002` (Navegação):** O Cardume deve ser acessível pelo menu principal do Aquário.
- **`RI-003` (Responsividade / Dispositivos):** A interface deve ser responsiva e utilizável em desktop e celular.
- **`RI-004` (Sessão autenticada):** As telas devem reaproveitar a sessão autenticada do Aquário (e-mail acadêmico), sem exigir novo login.
- **`RI-005` (Feedback visual):** Toda ação (enviar proposta, aprovar, rejeitar, marcar interesse, editar, cancelar) deve dar retorno visual claro de sucesso ou erro.
- **`RI-006` (Validação de formulários e mensagens de erro):** Campos obrigatórios devem ser identificados e validados com mensagens de erro objetivas, no próprio campo.
- **`RI-007` (Acessibilidade):** A interface deve seguir boas práticas de acessibilidade: contraste adequado, navegação por teclado, textos alternativos e rótulos nos campos.
- **`RI-008` (Consistência terminológica):** Os termos devem ser consistentes em todas as telas (ex.: "Tenho interesse", "Proposta", "Evento aprovado", "Evento encerrado").
- **Privacidade (LGPD):** Consentimento explícito opt-in desativado por padrão nas preferências de e-mail (`RI-019` / `RN-005`) e aviso explícito antes de redirecionar para domínios externos (`RI-013` / `RNF-007`).

## Lacunas e divergências
- **Visualização em calendário (`RI-009` vs. `RF-001`):** `RI-009` especifica visualização em calendário na tela de listagem, mas não há requisito funcional explícito para visualização em calendário ou aviso de conflito de horário/local durante o cadastro (`RF-004`).
- **Tela "Minhas propostas" (`RI-016` vs. Catálogo de RF):** `RI-016` prevê uma tela listando as propostas submetidas pelo próprio usuário com status e justificativa de rejeição, funcionalidade implícita entre `RF-004`, `RF-005` e `RF-012`, sem RF exclusivo dedicado.
- **Granularidade das preferências de notificação (`RI-019` vs. `RF-008`):** `RI-019` assume dois controles independentes ("novos eventos" e "lembretes de eventos de interesse"), enquanto `RF-008` descreve a configuração de preferência sem explicitar se são um ou dois controles.
- **Protocolo de links externos (`RI-015` vs. `RNF-007`):** `RI-015` exige "apenas URLs válidas e seguras", enquanto `RNF-007` menciona `(HTTPS/HTTP)`.
- **Protótipos visuais:** links/imagens dos wireframes e protótipos (Figma) pendentes (`[a preencher]`).

> Não adicionar dados reais identificáveis em capturas de tela ou links públicos.
