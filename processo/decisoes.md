# Registro de decisões

Registrar decisões relevantes, inclusive as tomadas em reunião presencial. Recomenda-se 3–5 por marco.

## DEC-001 — Consulta pública da vitrine sem necessidade de login
- **Data:** 12/12/2026
- **Problema / necessidade:** Definir se visitantes não autenticados podem consultar eventos aprovados, encerrados e links externos de inscrição (`INC-011`).
- **Alternativas consideradas:** (A) Consulta pública aberta sem login, exigindo autenticação institucional apenas para ações de escrita/personalização; (B) Exigir login institucional até para visualizar a vitrine.
- **Critérios e argumentos:** Maximizar o alcance da divulgação de eventos do CI (inclusive para calouros que ainda não configuraram conta ou acessam links compartilhados), preservando a governança institucional nas submissões e interações.
- **Decisão e justificativa:** Adotada a alternativa **(A)** — `RF-001`, `RF-002`, `RF-003`, `RF-007` e `RF-013` são públicos; `RF-004` a `RF-006`, `RF-008`, `RF-011`, `RF-012`, `RF-014` e `RF-015` exigem sessão institucional (`RNF-001`).
- **Participantes e contribuições:** João Guilherme Santos (proposta e consolidação), Marquison de Sousa (adaptação no protótipo frontend removendo login público), Pedro Henrique Cavalcanti e Anna Livia Cavalcante (revisão).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `01-visao.md`, `RF-001` a `RF-003`, `RF-007`, `RF-013`, `RNF-001`, `UC-003`, `UC-004`, `UC-006`, `UC-011`, `RI-004`.
- **Issue / PR:** Commit `1588d68` (`REV-003`, sem issue separada) e PR #1 (`2027849`).

## DEC-002 — Status `Rejeitado` como estado final do ciclo de vida do evento
- **Data:** 12/12/2026
- **Problema / necessidade:** Definir o ciclo formal de estados do evento e se uma proposta rejeitada poderia ser editada e reenviada no mesmo registro (`INC-004`).
- **Alternativas consideradas:** (A) Permitir editar e reenviar a mesma proposta rejeitada; (B) Definir `Rejeitado` como estado final (somente leitura com justificativa em "Minhas Propostas"), exigindo nova proposta caso o autor queira submeter novamente.
- **Critérios e argumentos:** Simplicidade do modelo de estados, preservação íntegra do histórico/auditoria da decisão de moderação e prevenção de ciclos infinitos de reenvio sobre o mesmo ID.
- **Decisão e justificativa:** Adotada a alternativa **(B)** — `Rejeitado`, `Cancelado` e `Encerrado` são estados finais (`RN-007`), e o autor consulta a justificativa em `RF-015` ("Minhas Propostas").
- **Participantes e contribuições:** João Guilherme Santos (modelagem de estados e criação de `RF-015`), Pedro Henrique Cavalcanti e Yuri Marinho (revisão de fluxo).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `01-visao.md`, `04-regras-negocio.md`, `RF-005`, `RF-011`, `RF-015`, `RN-007`, `UI-005`.
- **Issue / PR:** Commit `1588d68` (`REV-002`, sem issue separada) e PR #1 (`2027849`).

## DEC-003 — Revalidação obrigatória para qualquer edição do autor pós-aprovação
- **Data:** 12/12/2026
- **Problema / necessidade:** Eliminar conflito entre `RF-011`, `RN-003` e `RN-006` quanto ao que o autor pode editar após aprovação e quando notificar interessados (`INC-001`, `INC-002`, `INC-003`).
- **Alternativas consideradas:** (A) Revalidar apenas campos críticos e aplicar campos não críticos diretamente; (B) Exigir nova validação do gestor para qualquer edição feita pelo autor após aprovação; (C) Bloquear totalmente edições pelo autor após aprovação.
- **Critérios e argumentos:** Evitar que alterações em título ou descrição descaracterizem um evento já chancelado oficialmente por um grupo/laboratório sem ciência dos gestores, mantendo autonomia de edição direta apenas aos gestores do grupo.
- **Decisão e justificativa:** Adotada a alternativa **(B)** — qualquer edição do autor em evento `Aprovado` retorna o status a `Pendente de Validação` (ocultando-o até reaprovação), e avisos de alteração crítica aos interessados só são enviados após a nova aprovação do gestor.
- **Participantes e contribuições:** João Guilherme Santos (análise de conflito `RF-011` × `RN-003` × `RN-006`), Pedro Henrique Cavalcanti e Kayke Torreão Borges (revisão de impacto em casos de uso).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `RF-009`, `RF-011`, `RN-003`, `RN-006`, `UC-009`, `RI-024`.
- **Issue / PR:** Commit `1588d68` (`REV-002`, sem issue separada) e PR #1 (`2027849`).

## DEC-004 — Inclusão da visualização em calendário no MVP sem detecção automática de conflitos
- **Data:** 12/12/2026
- **Problema / necessidade:** Alinhar a dor de visibilidade de agendas das entrevistas (`ENT-001`) e o requisito de interface `RI-009` com o catálogo de requisitos funcionais (`LAC-001`).
- **Alternativas consideradas:** (A) Visualização em calendário + alerta automático de choque de horário/local no cadastro; (B) Visualização em calendário no `RF-001` e detecção automática de conflito fora do escopo do MVP; (C) Apenas listagem textual.
- **Critérios e argumentos:** Locais são informados em texto livre ou links virtuais, o que tornaria a detecção automática sujeita a falsos positivos/negativos no MVP; o calendário unificado já permite aos organizadores consultar datas ocupadas visualmente.
- **Decisão e justificativa:** Adotada a alternativa **(B)** — visualização em calendário incorporada ao `RF-001`, e detecção automática de conflito registrada como escopo excluído em `01-visao.md`.
- **Participantes e contribuições:** João Guilherme Santos (alinhamento de escopo e requisitos), Marquison de Sousa (implementação da tela de calendário no `frontend-cardume`) e equipe Cardume (feedback da validação).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `01-visao.md`, `RF-001`, `RF-002`, `RF-004`, `UI-001`.
- **Issue / PR:** Commit `1588d68` (`REV-004`, sem issue separada) e PR #1 (`2027849`).

## DEC-005 — Elegibilidade apenas de grupos com gestor ativo, papéis RBAC e limite de 5 propostas pendentes
- **Data:** 12/12/2026
- **Problema / necessidade:** Evitar propostas eternamente pendentes em grupos sem gestor (`INC-006`), formalizar o papel de administrador no RBAC (`INC-005`) e mitigar spam de submissões (`LAC-002`).
- **Alternativas consideradas:** (A) Ocultar grupos sem gestor ativo no formulário + limitar a 5 propostas pendentes simultâneas por usuário; (B) Escalar propostas sem gestor ao Administrador sem limite de propostas.
- **Critérios e argumentos:** Garante curadoria descentralizada real pelo próprio grupo responsável e protege os painéis de moderação contra sobrecarga ou abuso.
- **Decisão e justificativa:** Adotada a alternativa **(A)**, formalizando também os 4 papéis (`Visitante`, `Usuário Autenticado`, `Gestor de Grupo`, `Administrador`) em `RNF-002` e criando a regra `RN-008`.
- **Participantes e contribuições:** João Guilherme Santos (formalização dos 4 papéis RBAC e `RN-008`), Pedro Henrique Cavalcanti e Kayke Torreão Borges (revisão).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `RF-004`, `RF-014`, `RNF-002`, `RN-002`, `RN-008`, `UI-004`.
- **Issue / PR:** Commit `1588d68` (`REV-003`, sem issue separada) e PR #1 (`2027849`).

## DEC-006 — Preservação histórica de interesses e acesso à lista nominal restrito aos gestores do grupo
- **Data:** 12/12/2026
- **Problema / necessidade:** Definir o destino dos interesses no cancelamento (`INC-013`) e a política de privacidade LGPD sobre quem marcou interesse (`LAC-003`).
- **Alternativas consideradas:** (A) Exibir apenas contagem numérica a todos (nem gestores veem nomes); (B) Preservar registros no cancelamento para aviso/histórico, exibir contagem pública numérica e permitir que gestores vinculados ao grupo responsável vejam a lista de interessados; (C) Apagar interesses ao cancelar.
- **Critérios e argumentos:** Equilibra privacidade pública dos discentes na vitrine aberta com a utilidade organizacional (dimensionamento de sala e comunicação legítima) para os gestores oficiais da entidade promotora.
- **Decisão e justificativa:** Adotada a alternativa **(B)**, protegida por autorização por grupo no RBAC (`RNF-002`).
- **Participantes e contribuições:** João Guilherme Santos (proposta de política LGPD/privacidade), Anna Livia Cavalcante e Pedro Henrique Cavalcanti (revisão).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `01-visao.md`, `RF-003`, `RF-006`, `RF-012`, `RNF-002`, `RN-004`, `UC-004`, `UC-005`.
- **Issue / PR:** Commit `1588d68` (`REV-004`, sem issue separada) e PR #1 (`2027849`).

## DEC-007 — Controles opt-in independentes de notificação, lembrete padrão de 24h e criação do `RF-015`
- **Data:** 12/12/2026
- **Problema / necessidade:** Alinhar `RF-008` com `RI-019` (`INC-010`), fixar valor padrão de antecedência em `RF-010` (`INC-009`) e dar cobertura funcional explícita à tela "Minhas Propostas" (`RI-016`).
- **Alternativas consideradas:** (A) Dois toggles separados em `RF-008`, padrão de 24h em `RF-010` e criação do `RF-015`; (B) Incorporar "Minhas Propostas" dentro do `RF-004`; (C) Controle único de notificações.
- **Critérios e argumentos:** Granularidade de consentimento recomendada pela LGPD, previsibilidade de teste para o lembrete e rastreabilidade 1:1 clara para a tela `RI-016`.
- **Decisão e justificativa:** Adotada a alternativa **(A)**.
- **Participantes e contribuições:** João Guilherme Santos (alinhamento `RF-008`/`RF-010`/`RF-015` com `RI-016` e `RI-019`), Anna Livia Cavalcante e Kayke Torreão Borges (revisão).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `03-requisitos.md`, `RF-008`, `RF-009`, `RF-010`, `RF-015`, `RN-005`, `UC-001`, `UI-005`, `UI-007`.
- **Issue / PR:** Commit `1588d68` (`REV-004`, sem issue separada) e PR #1 (`2027849`).

## DEC-008 — Exigência estrita de `HTTPS`, métricas fechadas de desempenho, fuso `UTC-3` e log de auditoria
- **Data:** 12/12/2026
- **Problema / necessidade:** Tornar `RNF-004` e `RNF-007` integralmente verificáveis e sanar lacunas de auditoria, acessibilidade e fuso horário (`INC-007`, `INC-008`, `LAC-004`, `LAC-005`).
- **Alternativas consideradas:** (A) Somente `HTTPS` em links externos, meta de 100 usuários simultâneos / 1.000 eventos com `p95 ≤ 2,0 s`, fuso `America/Fortaleza (UTC-3)` e log de auditoria obrigatório; (B) Permitir `HTTP` com aviso e omitir auditoria no MVP.
- **Critérios e argumentos:** Segurança contra redirecionamentos inseguros, testabilidade objetiva via teste de carga e rastreabilidade administrativa para suportar o RBAC.
- **Decisão e justificativa:** Adotada a alternativa **(A)**.
- **Participantes e contribuições:** João Guilherme Santos (quantificação de métricas e segurança `HTTPS`/auditoria), Marquison de Sousa e Pedro Henrique Cavalcanti (revisão técnica).
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `RNF-002`, `RNF-003`, `RNF-004`, `RNF-007`, `RF-004`, `RF-005`, `RF-011` a `RF-014`, `RN-007`.
- **Issue / PR:** Commit `1588d68` (`REV-001`, `REV-003`, `REV-004`, sem issue separada).

## DEC-009 — Sugestões do teste de tarefas `VAL-004` fora do escopo do MVP
- **Data:** 14/12/2026
- **Problema / necessidade:** No `VAL-004`, participantes pediram funções que o SRS não prevê: pedido de ingresso em grupos com aceite de um líder (P2, P4), chat e comunicados privados por evento (P2), central de notificações dentro do sistema (P5) e imagens de capa nos eventos (P1).
- **Alternativas consideradas:** (A) Incluir as funções no MVP como novos RFs; (B) Registrá-las como candidatas a requisitos pós-MVP e manter o escopo atual; (C) Descartá-las.
- **Critérios e argumentos:** O pedido de ingresso e o chat mudam o modelo de grupos, que hoje só tem gestores (`RN-002`, `RF-014`), e trazem moderação de conteúdo e novos dados pessoais (LGPD). A central no sistema duplicaria o canal de e-mail já especificado (`RF-009`, `RF-010`). Nenhuma das sugestões impediu a conclusão das tarefas (5/5).
- **Decisão e justificativa:** Adotada a alternativa **(B)**. As quatro sugestões ficam registradas para a próxima versão do SRS; no MVP, o sino continua abrindo as preferências de e-mail (`RF-008`).
- **Participantes e contribuições:** Marquison de Sousa (condução do teste e consolidação das sugestões), equipe Cardume (revisão).
- **Divergências / pendências:** Avaliar na implementação se o ícone de sino deve ser trocado, já que o P5 esperava uma lista de avisos.
- **Impacto:** `docs/07-validacao.md`, `processo/mudancas.md`, `docs/evidencias/VAL-004-sessoes.md`.
- **Issue / PR:** `REV-007`.

## DEC-010 — Unificação de nomenclaturas administrativas no RBAC
- **Data:** 14/12/2026
- **Problema / necessidade:** Os artefatos usavam “Coordenador autorizado” e “Coordenador de grupo” como alternativa ao papel `Administrador`, sugerindo um quinto papel ou permissão implícita não definida no RBAC.
- **Alternativas consideradas:** (A) Criar um quinto papel `Coordenador`; (B) manter coordenação como título funcional sem alterar o RBAC, exigindo explicitamente o papel `Administrador` para ações administrativas.
- **Critérios e argumentos:** A implementação já estabelece quatro papéis verificáveis. Criar outra nomenclatura ampliaria a matriz de autorização sem necessidade e poderia conceder privilégios por cargo em vez de papel institucional.
- **Decisão e justificativa:** Adotada a alternativa **(B)**. A expressão “coordenador de grupo” pode identificar uma função organizacional em textos de contexto, mas não integra a matriz RBAC. Somente contas com o papel `Administrador` podem criar grupos e vincular ou desvincular gestores.
- **Participantes e contribuições:** Equipe Cardume, com revisão da incoerência identificada na análise de consistência.
- **Divergências / pendências:** Nenhuma.
- **Impacto:** `RF-014`, `RNF-002`, `UC-012`, `docs/01-visao.md`, `docs/05-casos-de-uso.md`, `docs/08-rastreabilidade.md`.
- **Issue / PR:** Sem issue separada; deve ser registrado em PR da correção documental.
