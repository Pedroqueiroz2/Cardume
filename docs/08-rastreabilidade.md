# 8. Rastreabilidade e consistência

## Matriz de rastreabilidade (Requisito ↔ Origem, Regras, Casos de Uso e Interface)

| Necessidade / origem | Requisito | Regra | Caso de uso | Protótipo / Interface | Validação | Situação |
|---|---|---|---|---|---|---|
| ENT-001, BRS-001, DEC-001, DEC-004 | RF-001 | RN-001, RN-007 | UC-003 | UI-001 (RI-009) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-001 | RF-002 | RN-001, RN-007 | UC-003, UC-011 | UI-002 (RI-010) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-001, DEC-006 | RF-003 | RN-001, RN-004, RN-007 | UC-004 | UI-003 (RI-011) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-005 | RF-004 | RN-001, RN-002, RN-008 | UC-001 | UI-004 (RI-014, RI-015) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-002 | RF-005 | RN-001, RN-003, RN-007 | UC-002, UC-008 | UI-006 (RI-017, RI-018) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-006 | RF-006 | RN-004, RN-007 | UC-005 | UI-003 (RI-012), UI-006 (RI-017) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-001, DEC-008 | RF-007 | — | UC-006 | UI-003 (RI-013) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-007 | RF-008 | RN-005 | UC-007 | UI-007 (RI-019) | VAL-001, VAL-003; VAL-004 (planejado) | Revisado em SRS/UC (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-007 | RF-009 | RN-005, RN-006 | UC-008 | UI-008 (RI-020) | VAL-001, VAL-003 (revisão documental); teste de entrega SMTP após implementação do backend | Revisado em SRS/UC; verificação técnica de SMTP futura |
| ENT-001, BRS-001, DEC-007 | RF-010 | RN-005, RN-007 | UC-008 | UI-008 (RI-020) | VAL-001, VAL-003 (revisão documental); teste do agendador de lembretes e entrega SMTP após implementação | Revisado em SRS/UC; verificação técnica de agendamento e SMTP futura |
| ENT-001, BRS-001, DEC-003 | RF-011 | RN-001, RN-003, RN-006, RN-008 | UC-009, UC-008 | UI-012 (RI-024) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-006 | RF-012 | RN-003, RN-004, RN-007 | UC-010, UC-008 | UI-013 (RI-025) | VAL-001, VAL-003; VAL-004 (planejado) | Revisado em SRS/UC (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-001 | RF-013 | RN-007 | UC-011 | UI-010 (RI-022) | VAL-001, VAL-002, VAL-003; VAL-004 (planejado) | Validado em baixa fidelidade/revisão (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-005 | RF-014 | RN-002 | UC-012 | UI-011 (RI-023) | VAL-001, VAL-003; VAL-004 (planejado) | Revisado em SRS/UC (VAL-004 pendente) |
| BRS-001, RI-016, DEC-002, DEC-007 | RF-015 | RN-001, RN-007, RN-008 | UC-001 | UI-005 (RI-016) | VAL-001, VAL-003; VAL-004 (planejado) | Revisado em SRS/UC (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-001 | RNF-001 | — | UC-001 a UC-007, UC-009 a UC-012 | RI-004 | VAL-001, VAL-002, VAL-003 (revisões documental/protótipo); teste de autenticação integrada ao Aquário após implementação | Revisado em SRS/UC; verificação técnica futura no backend integrado |
| ENT-001, BRS-001, DEC-005, DEC-008 | RNF-002 | RN-003, RN-004 | UC-002, UC-004, UC-005, UC-009, UC-010, UC-012 | UI-006, UI-011, UI-013 | VAL-001, VAL-003 (revisão documental); testes automatizados RBAC/auditoria após implementação | Revisado em SRS/UC; verificação técnica futura no backend |
| ENT-001, BRS-001, DEC-008 | RNF-003 | RN-007 | UC-001 a UC-007, UC-009 a UC-012 | RI-001 a RI-008, UI-009 (RI-021) | VAL-001, VAL-002, VAL-003; VAL-004 (inspeção Lighthouse/responsividade) | Parcialmente verificado no frontend (VAL-004 pendente) |
| ENT-001, BRS-001, DEC-008 | RNF-004 | — | UC-003, UC-004, UC-011 | UI-001, UI-002, UI-010 | Métrica definida na SRS; teste de carga p95 ≤ 2,0 s após implementação | Métrica definida; teste de carga futuro em homologação |
| ENT-001, BRS-001 | RNF-005 | RN-005 | UC-008 | UI-008 (RI-020) | Critérios de resiliência definidos na SRS; teste da fila SMTP após implementação | Revisado em SRS; verificação técnica futura no backend |
| ENT-001, BRS-001 | RNF-006 | — | Todos (UC-001 a UC-012) | RI-001, RI-002 | Revisão de integração no repositório oficial do Aquário após implementação | Revisado em SRS; revisão técnica futura no repositório oficial |
| ENT-001, BRS-001, DEC-008 | RNF-007 | — | UC-001, UC-004, UC-006, UC-009 | UI-003 (RI-013), UI-004 (RI-015) | VAL-001, VAL-003; VAL-004 (teste de URL HTTPS e aviso de saída) | Revisado em SRS/UC (VAL-004 pendente) |

**Leitura das situações:** `VAL-001` e `VAL-003` registram revisões documentais; `VAL-002` e `VAL-004`, avaliações de protótipos. Nenhuma delas representa execução dos testes técnicos descritos nos requisitos. Como o backend ainda não foi implementado, as verificações de SMTP/agendador, autenticação integrada, RBAC/auditoria, carga e integração com o Aquário ficam para a fase de implementação e homologação e devem ser registradas como validações próprias quando planejadas/executadas. Elas não são testes executáveis nem bloqueios desta etapa da SRS.

## Rastreabilidade por Caso de Uso (`UC` → `RF`, `RNF`, `RN`)
- **UC-001 (Cadastrar e acompanhar proposta de evento):** `RF-004`, `RF-015` | `RNF-001`, `RNF-003`, `RNF-006`, `RNF-007` | `RN-001`, `RN-002`, `RN-007`, `RN-008`
- **UC-002 (Validar proposta de evento):** `RF-005` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006` | `RN-001`, `RN-003`, `RN-006`, `RN-007`, `RN-008`
- **UC-003 (Consultar e filtrar eventos):** `RF-001`, `RF-002` | `RNF-001`, `RNF-003`, `RNF-004`, `RNF-006` | `RN-001`, `RN-007`
- **UC-004 (Visualizar detalhes do evento):** `RF-003` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-004`, `RNF-006`, `RNF-007` | `RN-001`, `RN-003`, `RN-004`, `RN-007`
- **UC-005 (Demonstrar interesse):** `RF-006` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006` | `RN-004`, `RN-005`, `RN-007`
- **UC-006 (Acessar inscrição externa):** `RF-007` | `RNF-001`, `RNF-006`, `RNF-007` | Nenhuma regra específica
- **UC-007 (Gerenciar preferências de notificação):** `RF-008` | `RNF-001`, `RNF-003`, `RNF-006` | `RN-005`
- **UC-008 (Enviar notificações):** `RF-009`, `RF-010` (participa também de `RF-005`, `RF-011`, `RF-012`) | `RNF-005`, `RNF-006` | `RN-004`, `RN-005`, `RN-006`, `RN-007`
- **UC-009 (Editar evento):** `RF-011` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006`, `RNF-007` | `RN-001`, `RN-003`, `RN-005`, `RN-006`, `RN-007`, `RN-008`
- **UC-010 (Cancelar evento):** `RF-012` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006` | `RN-003`, `RN-004`, `RN-005`, `RN-007`, `RN-008`
- **UC-011 (Consultar eventos encerrados):** `RF-002`, `RF-013` | `RNF-001`, `RNF-003`, `RNF-004`, `RNF-006` | `RN-004`, `RN-007`
- **UC-012 (Gerenciar grupos e gestores):** `RF-014` | `RNF-001`, `RNF-002`, `RNF-003`, `RNF-006` | `RN-002`

## Inspeção de consistência
- [x] Todo requisito tem origem ou justificativa documentada
- [x] Todo RF importante está coberto por caso de uso ou justificativa
- [x] Protótipos/interfaces (`RI-001` a `RI-025`) não introduzem funções sem requisito ou decisão
- [x] Regras de negócio aparecem nos fluxos relevantes (`UC-001` a `UC-012` detalhados em `docs/casos-de-uso/`)
- [x] Alterações aprovadas (`DEC-001` a `DEC-008`) foram propagadas aos artefatos afetados
- [x] Relações foram conferidas; não apenas copiadas automaticamente

## Problemas encontrados (histórico da inspeção de consistência)

### Inconsistências e ambiguidades auditadas e resolvidas
| ID | Artefatos em conflito | Problema identificado | Resolução adotada | Gravidade | Issue | Situação |
|---|---|---|---|---|---|---|
| INC-001 | RF-011 × RN-003 | `RF-011` dizia que o autor podia editar, mas `RN-003` falava em "solicitar edições". | Padronizado em `RF-011`, `RN-003` e `RN-006` que qualquer edição do autor pós-aprovação exige revalidação integral pelo gestor (`DEC-003`). | G2 | Commit `1588d68` (`REV-002`, sem issue separada) | Resolvido (`DEC-003`) |
| INC-002 | RN-006 × RF-011 | Não estava definido o que ocorria ao editar campos não críticos pós-aprovação. | Definido que qualquer edição feita pelo autor após aprovação retorna o evento para `Pendente de Validação` (`DEC-003`). | G2 | Commit `1588d68` (`REV-002`, sem issue separada) | Resolvido (`DEC-003`) |
| INC-003 | RN-006 × RF-011 | Notificação de alteração crítica iria aos interessados com o evento oculto em revalidação. | Definido que na edição pelo autor o disparo aos interessados ocorre somente após a nova aprovação do gestor (`DEC-003`). | G2 | Commit `1588d68` (`REV-002`, sem issue separada) | Resolvido (`DEC-003`) |
| INC-004 | RF-004, RF-005, RF-012, RF-013, RN-007 | Status espalhados e comportamento de `Rejeitado` indefinido. | Incluído diagrama de estados em `04-regras-negocio.md`, criado `RF-015` e definido `Rejeitado` como estado final sem reenvio (`DEC-002`). | G2 | Commit `1588d68` (`REV-002`, sem issue separada) | Resolvido (`DEC-002`) |
| INC-005 | RF-014 × RNF-002 | Papel de administrador citado em `RF-014` não constava no RBAC (`RNF-002`). | Formalizados os 4 papéis (`Visitante`, `Usuário Autenticado`, `Gestor de Grupo`, `Administrador`) em `RNF-002` (`DEC-005`). | G2 | Commit `1588d68` (`REV-003`, sem issue separada) | Resolvido (`DEC-005`) |
| INC-006 | RN-002 / RF-005 | Grupo sem gestor deixaria propostas pendentes indefinidamente. | `RN-002`, `RF-004` e `RF-014` passaram a exigir ao menos 1 gestor ativo para o grupo ser elegível a propostas (`DEC-005`). | G1 | Commit `1588d68` (`REV-003`, sem issue separada) | Resolvido (`DEC-005`) |
| INC-007 | RNF-007 × RI-015 | `RNF-007` aceitava `HTTP`, contradizendo bloqueio de esquemas inseguros e `RI-015`. | Restrito exclusivamente a URLs com protocolo `HTTPS` (`DEC-008`). | G2 | Commit `1588d68` (`REV-003`, sem issue separada) | Resolvido (`DEC-008`) |
| INC-008 | RNF-004 | "Carga típica" não era mensurável. | Quantificado em 100 usuários simultâneos, base de 1.000 eventos e `p95 ≤ 2,0 s` (`DEC-008`). | G3 | Commit `1588d68` (`REV-001`, sem issue separada) | Resolvido (`DEC-008`) |
| INC-009 | RF-010 | Antecedência do lembrete não tinha valor padrão. | Definido padrão de 24 horas antes do início em `America/Fortaleza (UTC-3)` (`DEC-007`). | G3 | Commit `1588d68` (`REV-004`, sem issue separada) | Resolvido (`DEC-007`) |
| INC-010 | RF-008 × RF-009 / RF-010 × RI-019 | `RF-008` sugeria controle único enquanto `RI-019` previa dois controles separados. | Padronizados dois controles independentes em `RF-008` ("novos eventos" e "lembretes") (`DEC-007`). | G3 | Commit `1588d68` (`REV-004`, sem issue separada) | Resolvido (`DEC-007`) |
| INC-011 | RF-001 a RF-003 × RNF-001 × RN-001 | Indefinição sobre consulta pública sem login. | Definida consulta pública sem login para `RF-001` a `RF-003`, `RF-007` e `RF-013` (`DEC-001`). | G2 | Commit `1588d68` (`REV-003`, sem issue separada) | Resolvido (`DEC-001`) |
| INC-012 | RF-001 × RF-013 × RN-007 | Transição automática de `Aprovado` para `Encerrado` pouco explícita nos RFs. | Explicitada transição automática em `UTC-3` em `RF-001`, `RF-013` e `RN-007` (`DEC-008`). | G4 | Commit `1588d68` (`REV-003`, sem issue separada) | Resolvido (`DEC-008`) |
| INC-013 | RF-006 × RF-012 | Destino das marcações de interesse ao cancelar evento não estava definido. | Interesses preservados para disparo de aviso de cancelamento e histórico, bloqueando alterações (`DEC-006`). | G3 | Commit `1588d68` (`REV-004`, sem issue separada) | Resolvido (`DEC-006`) |

### Lacunas auditadas e tratadas
| ID | Artefatos relacionados | Lacuna identificada | Resolução adotada | Gravidade | Issue | Situação |
|---|---|---|---|---|---|---|
| LAC-001 | ENT-001 (Problema 3) × RF-001, RI-009 | Conflito de agendas e visualização em calendário sem definição explícita no catálogo de RFs. | Visualização em calendário incorporada ao `RF-001`; detecção automática de conflito registrada como escopo excluído do MVP em `01-visao.md` (`DEC-004`). | G2 | Commit `1588d68` (`REV-004`, sem issue separada) | Resolvido (`DEC-004`) |
| LAC-002 | RF-004, RN-008 | Ausência de limite de propostas pendentes por usuário (risco de spam). | Criada `RN-008` limitando a 5 propostas `Pendentes de Validação` simultâneas por usuário (`DEC-005`). | G2 | Commit `1588d68` (`REV-003`, sem issue separada) | Resolvido (`DEC-005`) |
| LAC-003 | RF-003, RF-006, RNF-002 | Indefinição LGPD sobre visibilidade nominal de quem marcou interesse. | Exibição pública apenas numérica; lista nominal acessível somente aos gestores do grupo responsável (`DEC-006`). | G2 | Commit `1588d68` (`REV-004`, sem issue separada) | Resolvido (`DEC-006`) |
| LAC-004 | RF-005, RF-011, RF-012, RF-014, RNF-002 | Ausência de trilha de auditoria das ações administrativas e de moderação. | Incluído log obrigatório de auditoria (usuário, ação, status, timestamp `UTC-3`) em `RNF-002` (`DEC-008`). | G2 | Commit `1588d68` (`REV-003`, sem issue separada) | Resolvido (`DEC-008`) |
| LAC-005 | RNF-003, RI-007, RN-007 | Acessibilidade e fuso horário ausentes nos RNFs. | Incorporados critérios WCAG 2.1 AA e fuso `America/Fortaleza (UTC-3)` em `RNF-003` e `RN-007` (`DEC-008`). | G3 | Commit `1588d68` (`REV-004`, sem issue separada) | Resolvido (`DEC-008`) |
