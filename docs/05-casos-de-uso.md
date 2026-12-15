# 5. Modelagem e casos de uso

## Diagrama
![Diagrama UML de casos de uso do Cardume](diagramas/diagrama-UML-Casos-de-Uso.svg)

> Diagrama UML padrão cobrindo todos os 12 casos de uso (`UC-001` a `UC-012`), com generalização entre `Visitante`, `Usuário autenticado` e `Gestor de grupo` e relações `<<include>>` e `<<extend>>`.

## Catálogo
| ID     | Objetivo do ator                                         | Atores                                                               | RF relacionados                                             | Especificação                       |
| ------ | -------------------------------------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------- |
| UC-001 | Cadastrar e acompanhar proposta de evento                | Usuário autenticado                                                  | RF-004, RF-015                                              | [UC-001.md](casos-de-uso/UC-001.md) |
| UC-002 | Validar proposta de evento                               | Gestor/representante de grupo                                        | RF-005                                                      | [UC-002.md](casos-de-uso/UC-002.md) |
| UC-003 | Consultar e filtrar eventos (lista e calendário)         | Visitante; Usuário autenticado                                       | RF-001, RF-002                                              | [UC-003.md](casos-de-uso/UC-003.md) |
| UC-004 | Visualizar detalhes do evento                            | Visitante; Usuário autenticado; Gestor de grupo                      | RF-003                                                      | [UC-004.md](casos-de-uso/UC-004.md) |
| UC-005 | Demonstrar interesse                                     | Usuário autenticado; Gestor de grupo (consulta de interessados)      | RF-006                                                      | [UC-005.md](casos-de-uso/UC-005.md) |
| UC-006 | Acessar inscrição externa                                | Visitante; Usuário autenticado; Plataforma Externa de Inscrição      | RF-007                                                      | [UC-006.md](casos-de-uso/UC-006.md) |
| UC-007 | Gerenciar preferências de notificação                    | Usuário autenticado                                                  | RF-008                                                      | [UC-007.md](casos-de-uso/UC-007.md) |
| UC-008 | Enviar notificações (novo evento, lembrete e alterações) | Gatilho Temporal / Sistema; Provedor de E-mail Acadêmico             | RF-009, RF-010 (participa também de RF-005, RF-011, RF-012) | [UC-008.md](casos-de-uso/UC-008.md) |
| UC-009 | Editar evento                                            | Autor da proposta; Gestor/representante de grupo                     | RF-011                                                      | [UC-009.md](casos-de-uso/UC-009.md) |
| UC-010 | Cancelar evento                                          | Gestor/representante de grupo; Autor da proposta (enquanto pendente) | RF-012                                                      | [UC-010.md](casos-de-uso/UC-010.md) |
| UC-011 | Consultar eventos encerrados                             | Visitante; Usuário autenticado                                       | RF-002, RF-013                                              | [UC-011.md](casos-de-uso/UC-011.md) |
| UC-012 | Gerenciar grupos e gestores                              | Administrador do Aquário UFPB (coordenadores atuam somente se tiverem esse tipo de acesso) | RF-014                                                      | [UC-012.md](casos-de-uso/UC-012.md) |

## Cobertura
- **Cobertura completa dos requisitos do MVP:** Todos os **12 casos de uso (`UC-001` a `UC-012`)** foram especificados integralmente em `docs/casos-de-uso/` com pré-condições, gatilho, fluxo principal, fluxos alternativos, exceções, pós-condições de sucesso/falha e rastreabilidade explícita para os 15 requisitos funcionais (`RF-001` a `RF-015`), os 7 requisitos não funcionais (`RNF-001` a `RNF-007`), as 8 regras de negócio (`RN-001` a `RN-008`) e as 13 telas/fluxos de interface (`UI-001` a `UI-013`).
- **Casos mantidos fora do escopo do módulo Cardume:**
  - *Autenticação institucional (login/cadastro de conta acadêmica):* responsabilidade pré-existente do núcleo da plataforma Aquário UFPB, apenas consumida via sessão unificada (`RNF-001`, `RI-004`).
  - *Inscrição interna em eventos, controle de presença e emissão de certificados:* excluídos do MVP em [01-visao.md](01-visao.md), sendo atendidos por redirecionamento seguro `HTTPS` (`UC-006` / `RF-007`).
  - *Detecção automática de colisão de salas/horários e reenvio sobre o mesmo registro rejeitado:* excluídos deliberadamente por `DEC-004` e `DEC-002`, respectivamente.
