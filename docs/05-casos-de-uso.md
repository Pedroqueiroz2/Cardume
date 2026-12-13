# 5. Modelagem e casos de uso

## Diagrama
[a preencher — inserir imagem em `docs/evidencias/` ou diagrama Mermaid de casos de uso; conferir atores, fronteira do sistema e relacionamentos.]

## Catálogo
| ID | Objetivo do ator | Atores | RF relacionados | Especificação |
|---|---|---|---|---|
| UC-001 | Cadastrar e acompanhar proposta de evento | Usuário autenticado | RF-004, RF-015 | [UC-001.md](casos-de-uso/UC-001.md) |
| UC-002 | Validar proposta de evento | Gestor/representante de grupo | RF-005 | [UC-002.md](casos-de-uso/UC-002.md) |
| UC-003 | Consultar e filtrar eventos (lista e calendário) | Visitante; Usuário autenticado | RF-001, RF-002 | [UC-003.md](casos-de-uso/UC-003.md) |
| UC-004 | Visualizar detalhes do evento | Visitante; Usuário autenticado; Gestor de grupo | RF-003 | [UC-004.md](casos-de-uso/UC-004.md) |
| UC-005 | Demonstrar interesse | Usuário autenticado; Gestor de grupo (consulta de interessados) | RF-006 | [UC-005.md](casos-de-uso/UC-005.md) |
| UC-006 | Acessar inscrição externa | Visitante; Usuário autenticado; Plataforma Externa de Inscrição | RF-007 | [UC-006.md](casos-de-uso/UC-006.md) |
| UC-007 | Gerenciar preferências de notificação | Usuário autenticado | RF-008 | [UC-007.md](casos-de-uso/UC-007.md) |
| UC-008 | Enviar notificações (novo evento, lembrete e alterações) | Serviço de notificações; Provedor de E-mail Acadêmico | RF-009, RF-010 (participa também de RF-005, RF-011, RF-012) | [UC-008.md](casos-de-uso/UC-008.md) |
| UC-009 | Editar evento | Autor da proposta; Gestor/representante de grupo | RF-011 | [UC-009.md](casos-de-uso/UC-009.md) |
| UC-010 | Cancelar evento | Gestor/representante de grupo; Autor da proposta (enquanto pendente) | RF-012 | [UC-010.md](casos-de-uso/UC-010.md) |
| UC-011 | Consultar eventos encerrados | Visitante; Usuário autenticado | RF-002, RF-013 | [UC-011.md](casos-de-uso/UC-011.md) |
| UC-012 | Gerenciar grupos e gestores | Administrador do Aquário UFPB / Coordenador de grupo | RF-014 | [UC-012.md](casos-de-uso/UC-012.md) |

## Cobertura
Todos os 15 requisitos funcionais (`RF-001` a `RF-015`), os 7 requisitos não funcionais (`RNF-001` a `RNF-007`, sendo `RNF-006` transversal a todos os casos de uso) e as 8 regras de negócio (`RN-001` a `RN-008`) estão associados a pelo menos um caso de uso, e todo caso de uso (`UC-001` a `UC-012`) está associado a pelo menos um requisito funcional.

**Pendência:** detalhar os fluxos principais, fluxos alternativos, exceções, pré-condições e pós-condições nas fichas individuais em `docs/casos-de-uso/`.
