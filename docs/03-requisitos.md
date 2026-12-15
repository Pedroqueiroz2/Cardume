# 3. Catálogo de requisitos

Preencher as fichas individuais em `docs/requisitos/` copiando `RF-MODELO.md` ou `RNF-MODELO.md` e renomeando. **Não usar o arquivo modelo como requisito real.**

## Funcionais
| ID     | Nome                                             | Prioridade (MoSCoW) | Status   | Origem                             | Arquivo                           |
| ------ | ------------------------------------------------ | ------------------- | -------- | ---------------------------------- | --------------------------------- |
| RF-001 | Consulta, Listagem e Calendário de Eventos       | Must                | Proposto | ENT-001, BRS-001, DEC-001, DEC-004 | [RF-001.md](requisitos/RF-001.md) |
| RF-002 | Busca e Filtragem de Eventos                     | Must                | Proposto | ENT-001, BRS-001, DEC-001          | [RF-002.md](requisitos/RF-002.md) |
| RF-003 | Visualização de Detalhes do Evento               | Must                | Proposto | ENT-001, BRS-001, DEC-001          | [RF-003.md](requisitos/RF-003.md) |
| RF-004 | Cadastro de Proposta de Evento                   | Must                | Proposto | ENT-001, BRS-001, DEC-005          | [RF-004.md](requisitos/RF-004.md) |
| RF-005 | Validação e Moderação de Eventos pelo Grupo      | Must                | Proposto | ENT-001, BRS-001, DEC-002          | [RF-005.md](requisitos/RF-005.md) |
| RF-006 | Demonstração de Interesse em Eventos             | Should              | Proposto | ENT-001, BRS-001, DEC-006          | [RF-006.md](requisitos/RF-006.md) |
| RF-007 | Acesso a Link Externo de Inscrição               | Should              | Proposto | ENT-001, BRS-001, DEC-001, DEC-008 | [RF-007.md](requisitos/RF-007.md) |
| RF-008 | Gestão de Preferências de Notificação por E-mail | Should              | Proposto | ENT-001, BRS-001, DEC-007          | [RF-008.md](requisitos/RF-008.md) |
| RF-009 | Notificação de Novos Eventos Publicados          | Should              | Proposto | ENT-001, BRS-001, DEC-007          | [RF-009.md](requisitos/RF-009.md) |
| RF-010 | Lembrete de Eventos com Interesse Marcado        | Could               | Proposto | ENT-001, BRS-001, DEC-007          | [RF-010.md](requisitos/RF-010.md) |
| RF-011 | Edição de Eventos                                | Must                | Proposto | ENT-001, BRS-001, DEC-003          | [RF-011.md](requisitos/RF-011.md) |
| RF-012 | Cancelamento de Eventos                          | Must                | Proposto | ENT-001, BRS-001, DEC-006          | [RF-012.md](requisitos/RF-012.md) |
| RF-013 | Visualização de Eventos Encerrados               | Must                | Proposto | ENT-001, BRS-001, DEC-001          | [RF-013.md](requisitos/RF-013.md) |
| RF-014 | Gestão de Vínculo de Gestores de Grupos          | Must                | Proposto | ENT-001, BRS-001, DEC-005, DEC-010  | [RF-014.md](requisitos/RF-014.md) |
| RF-015 | Acompanhamento de Minhas Propostas               | Must                | Proposto | BRS-001, RI-016, DEC-002, DEC-007  | [RF-015.md](requisitos/RF-015.md) |

## Não funcionais
| ID      | Atributo de qualidade                                                        | Critério verificável                                                                                                                                                                                                                                                                    | Prioridade (MoSCoW) | Arquivo                             |
| ------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | ----------------------------------- |
| RNF-001 | Segurança e Autenticação (Autenticação Institucional)                        | Consulta pública aberta para `RF-001` a `RF-003`, `RF-007` e `RF-013`; 100% das ações de escrita/personalização (`RF-004` a `RF-006`, `RF-008`, `RF-011`, `RF-012`, `RF-014`, `RF-015`) exigem sessão institucional ativa do Aquário UFPB.                                              | Must                | [RNF-001.md](requisitos/RNF-001.md) |
| RNF-002 | Segurança, tipos de acesso e auditoria                                   | Aplicação estrita dos 4 tipos de acesso (`Visitante`, `Usuário Autenticado`, `Gestor de Grupo`, `Administrador`) com bloqueio `403` a acessos indevidos e registro de log de auditoria (usuário, operação, timestamp `UTC-3`, status) em 100% das moderações, edições, cancelamentos e vínculos. | Must                | [RNF-002.md](requisitos/RNF-002.md) |
| RNF-003 | Usabilidade e Acessibilidade (Interface Responsiva, Consistente e Acessível) | Conformidade com o design system do Aquário UFPB, layout sem quebra entre `360px` e `1920px`, navegação por teclado/contraste adequado (`RI-007`) e exibição padronizada de datas/horários em `America/Fortaleza (UTC-3)`.                                                              | Must                | [RNF-003.md](requisitos/RNF-003.md) |
| RNF-004 | Desempenho (Tempo de Resposta da Listagem e Filtros)                         | Carregamento da vitrine (lista/calendário), eventos encerrados e aplicação de buscas/filtros com percentil 95 (`p95`) ≤ 2,0 segundos sob carga de até 100 usuários simultâneos e base de até 1.000 eventos.                                                                             | Should              | [RNF-004.md](requisitos/RNF-004.md) |
| RNF-005 | Confiabilidade (Persistência e Resiliência na Entrega de E-mails)            | Persistência em fila de 100% das notificações geradas e retentativa automática (mínimo de 3 tentativas com backoff) com log de erro em caso de indisponibilidade temporária do servidor SMTP.                                                                                           | Should              | [RNF-005.md](requisitos/RNF-005.md) |
| RNF-006 | Manutenibilidade (Integração Modular com o Aquário)                          | Estrutura modular desacoplada em conformidade com a arquitetura, linter, testes automatizados e diretrizes de contribuição do repositório oficial do Aquário UFPB.                                                                                                                      | Must                | [RNF-006.md](requisitos/RNF-006.md) |
| RNF-007 | Segurança (Validação `HTTPS` de Links Externos e Aviso de Redirecionamento)  | Aceitação exclusiva de URLs sintaticamente válidas com esquema `https://` (bloqueando `http://`, `javascript:`, `data:`) e exibição obrigatória de modal/aviso explícito antes de abrir domínios externos em nova aba.                                                                  | Must                | [RNF-007.md](requisitos/RNF-007.md) |

## Critério de priorização
Foi adotada a técnica **MoSCoW** (*Must*, *Should*, *Could*, *Won't*), combinando **valor para os stakeholders**, **risco de governança/segurança** e **dependência funcional**:
- **Must (`RF-001` a `RF-005`, `RF-011` a `RF-015`, `RNF-001` a `RNF-003`, `RNF-006`, `RNF-007`):** compõem o núcleo mínimo viável e seguro da vitrine governada. Sem submissão (`RF-004`), vínculo de gestores (`RF-014`), moderação (`RF-005`), acompanhamento das próprias propostas (`RF-015`), consulta pública em lista/calendário (`RF-001` a `RF-003`), edição/cancelamento com governança (`RF-011`, `RF-012`) e histórico automático de encerrados (`RF-013`, dado que `RN-007` arquiva eventos automaticamente), o sistema não resolve a fragmentação de eventos nem evita publicações não oficiais. Os RNFs *Must* garantem segurança institucional (`RNF-001`, `RNF-002`, `RNF-007`), consistência visual (`RNF-003`) e viabilidade de integração no Aquário (`RNF-006`).
- **Should (`RF-006` a `RF-009`, `RNF-004`, `RNF-005`):** agregam engajamento comunitário ("Tenho interesse", redirecionamento para inscrição externa opcional e alertas opt-in de novos eventos) e metas de desempenho/resiliência de e-mail importantes para a experiência, mas sua ausência temporária não inviabiliza o ciclo básico de publicação e consulta. `RF-007` foi classificado como *Should* porque nem todo evento exige link externo de inscrição (`MUD-001`).
- **Could (`RF-010`):** o disparo agendado de lembretes antes do evento depende de agendador assíncrono (cron/fila temporal) e da adesão prévia tanto ao botão "Tenho interesse" (`RF-006`) quanto ao opt-in específico (`RF-008`), sendo desejável após estabilização do fluxo principal.
- **Won't (neste MVP):** gestão interna de formulários de inscrição/certificados e detecção automática de conflito de agendas no cadastro (`DEC-004`), documentados como escopo excluído em [01-visao.md](01-visao.md).

## Checklist de qualidade
- [x] Cada requisito possui ID único, origem, prioridade e status
- [x] Cada RF descreve comportamento observável do sistema
- [x] Cada RNF apresenta condição e medida de verificação
- [x] Regras de negócio não estão confundidas com RF/RNF
- [x] Conflitos, dependências e exceções estão explícitos
- [x] Requisitos críticos possuem justificativa de prioridade
