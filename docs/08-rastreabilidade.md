# 8. Rastreabilidade e consistência

## Matriz de rastreabilidade (Requisito ↔ Origem, Regras, Casos de Uso e Interface)

| Necessidade / origem | Requisito | Regra | Caso de uso | Protótipo / Interface | Validação | Situação |
|---|---|---|---|---|---|---|
| ENT-001, BRS-001 | RF-001 | RN-001, RN-007 | UC-003 | UI-001 (RI-009) | [a preencher] | Em revisão (INC-011, INC-012) |
| ENT-001, BRS-001 | RF-002 | RN-001, RN-007 | UC-003, UC-011 | UI-002 (RI-010) | [a preencher] | Em revisão (INC-011, LAC-001) |
| ENT-001, BRS-001 | RF-003 | RN-001, RN-007 | UC-004 | UI-003 (RI-011) | [a preencher] | Em revisão (INC-011) |
| ENT-001, BRS-001 | RF-004 | RN-001, RN-002 | UC-001 | UI-004 (RI-014, RI-015), UI-005 (RI-016) | [a preencher] | Em revisão (INC-006, LAC-001, LAC-002) |
| ENT-001, BRS-001 | RF-005 | RN-001, RN-003 | UC-002, UC-008 | UI-005 (RI-016), UI-006 (RI-017, RI-018) | [a preencher] | Em revisão (INC-004, INC-006, LAC-004) |
| ENT-001, BRS-001 | RF-006 | RN-004, RN-007 | UC-005 | UI-003 (RI-012) | [a preencher] | Em revisão (INC-013, LAC-003) |
| ENT-001, BRS-001 | RF-007 | — | UC-006 | UI-003 (RI-013) | [a preencher] | A verificar |
| ENT-001, BRS-001 | RF-008 | RN-005 | UC-007 | UI-007 (RI-019) | [a preencher] | Em revisão (INC-010) |
| ENT-001, BRS-001 | RF-009 | RN-005 | UC-008 | UI-008 (RI-020) | [a preencher] | Em revisão (INC-010) |
| ENT-001, BRS-001 | RF-010 | RN-005 | UC-008 | UI-008 (RI-020) | [a preencher] | Em revisão (INC-009, INC-010) |
| ENT-001, BRS-001 | RF-011 | RN-003, RN-006 | UC-009, UC-008 | UI-012 (RI-024) | [a preencher] | Em revisão (INC-001, INC-002, INC-003, LAC-004) |
| ENT-001, BRS-001 | RF-012 | RN-003 | UC-010, UC-008 | UI-005 (RI-016), UI-013 (RI-025) | [a preencher] | Em revisão (INC-013) |
| ENT-001, BRS-001 | RF-013 | RN-007 | UC-011 | UI-010 (RI-022) | [a preencher] | Em revisão (INC-012) |
| ENT-001, BRS-001 | RF-014 | RN-002 | UC-012 | UI-011 (RI-023) | [a preencher] | Em revisão (INC-005, INC-006) |
| ENT-001, BRS-001 | RNF-001 | — | UC-001, UC-002, UC-005, UC-007, UC-009, UC-010, UC-012 | RI-004 | [a preencher] | Em revisão (INC-011) |
| ENT-001, BRS-001 | RNF-002 | RN-003 | UC-002, UC-009, UC-010, UC-012 | UI-006 (RI-017), UI-011 (RI-023), UI-013 (RI-025) | [a preencher] | Em revisão (INC-005, LAC-004) |
| ENT-001, BRS-001 | RNF-003 | — | UC-001 a UC-005, UC-007, UC-009 a UC-012 | RI-001 a RI-008, UI-009 (RI-021) | [a preencher] | Em revisão (LAC-005) |
| ENT-001, BRS-001 | RNF-004 | — | UC-003, UC-011 | UI-001, UI-002, UI-010 | [a preencher] | Em revisão (INC-008) |
| ENT-001, BRS-001 | RNF-005 | RN-005 | UC-008 | UI-008 (RI-020) | [a preencher] | A verificar |
| ENT-001, BRS-001 | RNF-006 | — | Todos (UC-001 a UC-012) | RI-001, RI-002 | [a preencher] | A verificar |
| ENT-001, BRS-001 | RNF-007 | — | UC-001, UC-004, UC-006, UC-009 | UI-003 (RI-013), UI-004 (RI-015) | [a preencher] | Em revisão (INC-007) |

## Rastreabilidade por Caso de Uso (`UC` → `RF`, `RNF`, `RN`)
- **UC-001 (Cadastrar proposta de evento):** `RF-004` | `RNF-001`, `RNF-003`, `RNF-006`, `RNF-007` | `RN-001`, `RN-002`
- **UC-002 (Validar proposta de evento):** `RF-005` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006` | `RN-001`, `RN-003`
- **UC-003 (Consultar e filtrar eventos):** `RF-001`, `RF-002` | `RNF-003`, `RNF-004`, `RNF-006` | `RN-001`, `RN-007`
- **UC-004 (Visualizar detalhes do evento):** `RF-003` | `RNF-003`, `RNF-006`, `RNF-007` | `RN-001`
- **UC-005 (Demonstrar interesse):** `RF-006` | `RNF-001`, `RNF-003`, `RNF-006` | `RN-004`, `RN-007`
- **UC-006 (Acessar inscrição externa):** `RF-007` | `RNF-006`, `RNF-007` | Nenhuma regra específica
- **UC-007 (Gerenciar preferências de notificação):** `RF-008` | `RNF-001`, `RNF-003`, `RNF-006` | `RN-005`
- **UC-008 (Enviar notificações):** `RF-009`, `RF-010` (participa também de `RF-005`, `RF-011`, `RF-012`) | `RNF-005`, `RNF-006` | `RN-005`
- **UC-009 (Editar evento):** `RF-011` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006`, `RNF-007` | `RN-003`, `RN-006`
- **UC-010 (Cancelar evento):** `RF-012` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006` | `RN-003`
- **UC-011 (Consultar eventos encerrados):** `RF-002`, `RF-013` | `RNF-003`, `RNF-004`, `RNF-006` | `RN-007`
- **UC-012 (Gerenciar grupos e gestores):** `RF-014` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006` | `RN-002`

## Inspeção de consistência
- [x] Todo requisito tem origem ou justificativa documentada
- [x] Todo RF importante está coberto por caso de uso ou justificativa
- [ ] Protótipos não introduzem funções sem requisito ou decisão
- [ ] Regras de negócio aparecem nos fluxos relevantes
- [ ] Alterações aprovadas foram propagadas aos artefatos afetados
- [x] Relações foram conferidas; não apenas copiadas automaticamente

## Problemas encontrados

### Inconsistências e ambiguidades identificadas na revisão
| ID | Artefatos em conflito | Problema | Sugestão registrada na revisão | Gravidade | Issue | Situação |
|---|---|---|---|---|---|---|
| INC-001 | RF-011 × RN-003 | `RF-011` diz que o autor pode editar o evento, mas `RN-003` diz que ele só pode solicitar edições. | Padronizar que o autor edita e que campos críticos geram revalidação (`RN-006`), ajustando `RN-003`. | [a preencher] | [a preencher] | Aberto |
| INC-002 | RN-006 × RF-011 | Não está definido o que ocorre quando o autor edita campos não críticos de um evento já aprovado. | Declarar que a edição de campos não críticos é aplicada diretamente. | [a preencher] | [a preencher] | Aberto |
| INC-003 | RN-006 × RF-011 | A notificação de alteração crítica vai aos interessados, mas o evento fica oculto até a revalidação. | Enviar a notificação aos interessados somente após a nova aprovação. | [a preencher] | [a preencher] | Aberto |
| INC-004 | RF-004, RF-005, RF-012, RF-013, RN-006, RN-007 | Os status do evento estão espalhados pelo documento e o status "Rejeitado" não é definido formalmente. | Incluir um diagrama de estados e definir se o autor pode corrigir e reenviar uma proposta rejeitada. | [a preencher] | [a preencher] | Aberto |
| INC-005 | RF-014 × RNF-002 | `RF-014` cita administradores ou coordenadores, mas o papel de administrador não existe no RBAC (`RNF-002`). | Definir formalmente os papéis: usuário, gestor de grupo e administrador. | [a preencher] | [a preencher] | Aberto |
| INC-006 | RN-002 / RF-005 | Se um grupo cadastrado não tiver gestor vinculado, a proposta ficaria pendente indefinidamente. | Criar regra de fallback (escalar ao administrador) ou impedir a seleção de grupos sem gestor. | [a preencher] | [a preencher] | Aberto |
| INC-007 | RNF-007 × RI-015 | `RNF-007` cita "protocolo seguro (HTTPS/HTTP)", porém HTTP não é seguro, o que contradiz o bloqueio de esquemas inseguros. | Aceitar somente HTTPS ou justificar eventual exceção. | [a preencher] | [a preencher] | Aberto |
| INC-008 | RNF-004 | O termo "carga típica" não é mensurável. | Quantificar a carga e o critério (ex.: 100 usuários simultâneos, percentil 95 de até 2 s). | [a preencher] | [a preencher] | Aberto |
| INC-009 | RF-010 | A antecedência do lembrete é "configurável pelo sistema", sem valor padrão definido. | Definir um valor padrão (ex.: 24 h antes do início). | [a preencher] | [a preencher] | Aberto |
| INC-010 | RF-008 × RF-009 / RF-010 × RI-019 | `RF-008` descreve uma preferência única para dois tipos de e-mail (novos eventos e lembretes), enquanto `RI-019` assumiu dois controles separados. | Definir explicitamente se são um ou dois controles. | [a preencher] | [a preencher] | Aberto |
| INC-011 | RF-001 a RF-003 × RNF-001 × RN-001 | Não está dito se visitantes sem login podem consultar eventos, enquanto `RN-001` fala em exibição "pública". | Declarar explicitamente se a consulta é pública ou exige login. | [a preencher] | [a preencher] | Aberto |
| INC-012 | RF-001 × RF-013 × RN-007 | A listagem principal mostra apenas "Aprovado" e "Encerrado" é outro status; está coerente, mas pouco explícito nos requisitos. | Citar em `RF-001` e `RF-013` que a transição é automática conforme `RN-007`. | [a preencher] | [a preencher] | Aberto |
| INC-013 | RF-006 × RF-012 | Não está definido o que acontece com as marcações de interesse quando um evento é cancelado. | Definir se os interesses são mantidos para histórico ou removidos junto com o cancelamento. | [a preencher] | [a preencher] | Aberto |

### Lacunas identificadas em relação às entrevistas (`ENT-001`) e requisitos não funcionais
| ID | Artefatos relacionados | Lacuna identificada | Sugestão registrada na revisão | Gravidade | Issue | Situação |
|---|---|---|---|---|---|---|
| LAC-001 | ENT-001 (Problema 3) × RF-001, RF-002, RF-004, RI-009 | Conflito de agendas e visibilidade de eventos de outras entidades não possuem requisito funcional explícito (`RF-001` e `RF-002` apenas listam e filtram). | Criar requisito de visualização em calendário com aviso de eventos no mesmo horário ou local ao cadastrar uma proposta. | [a preencher] | [a preencher] | Aberto |
| LAC-002 | RF-004 | Qualquer usuário autenticado pode submeter propostas sem limite, abrindo margem para spam e abuso. | Considerar regra de limite de propostas pendentes por usuário. | [a preencher] | [a preencher] | Aberto |
| LAC-003 | RF-006 (LGPD) | `RF-006` exibe apenas a contagem de interessados, sem definir se os gestores podem ver quem marcou interesse. | Definir regra de visibilidade/privacidade da lista de interessados. | [a preencher] | [a preencher] | Aberto |
| LAC-004 | RF-005, RF-011, RNF-002 | Não há requisito de registro de auditoria indicando quem aprovou, rejeitou ou editou um evento. | Avaliar inclusão de log/auditoria para suporte ao RBAC e eventuais contestações. | [a preencher] | [a preencher] | Aberto |
| LAC-005 | RNF-003, RI-007 | Acessibilidade consta apenas nos requisitos de interface (`RI-007`) e não há definição explícita de fuso horário nos RNFs. | Avaliar inclusão nos requisitos não funcionais. | [a preencher] | [a preencher] | Aberto |
