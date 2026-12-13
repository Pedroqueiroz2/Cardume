# 3. Catálogo de requisitos

Preencher as fichas individuais em `docs/requisitos/` copiando `RF-MODELO.md` ou `RNF-MODELO.md` e renomeando. **Não usar o arquivo modelo como requisito real.**

## Funcionais
| ID | Nome | Prioridade (MoSCoW) | Status | Origem | Arquivo |
|---|---|---|---|---|---|
| RF-001 | Consulta e Listagem de Eventos | Must | Proposto | ENT-001, BRS-001 | [RF-001.md](requisitos/RF-001.md) |
| RF-002 | Busca e Filtragem de Eventos | Must | Proposto | ENT-001, BRS-001 | [RF-002.md](requisitos/RF-002.md) |
| RF-003 | Visualização de Detalhes do Evento | Must | Proposto | ENT-001, BRS-001 | [RF-003.md](requisitos/RF-003.md) |
| RF-004 | Cadastro de Proposta de Evento | Must | Proposto | ENT-001, BRS-001 | [RF-004.md](requisitos/RF-004.md) |
| RF-005 | Validação e Moderação de Eventos pelo Grupo | Must | Proposto | ENT-001, BRS-001 | [RF-005.md](requisitos/RF-005.md) |
| RF-006 | Demonstração de Interesse em Eventos | Should | Proposto | ENT-001, BRS-001 | [RF-006.md](requisitos/RF-006.md) |
| RF-007 | Acesso a Link Externo de Inscrição | Should | Proposto | ENT-001, BRS-001 | [RF-007.md](requisitos/RF-007.md) |
| RF-008 | Gestão de Preferências de Notificação por E-mail | Should | Proposto | ENT-001, BRS-001 | [RF-008.md](requisitos/RF-008.md) |
| RF-009 | Notificação de Novos Eventos Publicados | Should | Proposto | ENT-001, BRS-001 | [RF-009.md](requisitos/RF-009.md) |
| RF-010 | Lembrete de Eventos com Interesse Marcado | Could | Proposto | ENT-001, BRS-001 | [RF-010.md](requisitos/RF-010.md) |
| RF-011 | Edição de Eventos | Must | Proposto | ENT-001, BRS-001 | [RF-011.md](requisitos/RF-011.md) |
| RF-012 | Cancelamento de Eventos | Must | Proposto | ENT-001, BRS-001 | [RF-012.md](requisitos/RF-012.md) |
| RF-013 | Visualização de Eventos Encerrados | Must | Proposto | ENT-001, BRS-001 | [RF-013.md](requisitos/RF-013.md) |
| RF-014 | Gestão de Vínculo de Gestores de Grupos | Must | Proposto | ENT-001, BRS-001 | [RF-014.md](requisitos/RF-014.md) |

## Não funcionais
| ID | Atributo de qualidade | Critério verificável | Prioridade (MoSCoW) | Arquivo |
|---|---|---|---|---|
| RNF-001 | Segurança e Autenticação (Autenticação Institucional) | Funcionalidades autenticadas (RF-004, RF-005, RF-006, RF-008, RF-011, RF-012, RF-014) devem utilizar exclusivamente a autenticação institucional (e-mail acadêmico da UFPB) integrada ao Aquário UFPB. | Must | [RNF-001.md](requisitos/RNF-001.md) |
| RNF-002 | Segurança e Autorização (Controle de Acesso Baseado em Papéis — RBAC) | Apenas usuários previamente vinculados como gestores/representantes de uma entidade (RF-014) podem aprovar, rejeitar, editar diretamente sem revalidação ou cancelar eventos já aprovados associados a ela. | Must | [RNF-002.md](requisitos/RNF-002.md) |
| RNF-003 | Usabilidade (Interface Responsiva e Consistente) | A interface deve seguir o design system e componentes visuais do Aquário UFPB, adaptando-se responsivamente a dispositivos móveis e desktops sem perda de legibilidade ou funcionalidade. | Must | [RNF-003.md](requisitos/RNF-003.md) |
| RNF-004 | Desempenho (Tempo de Resposta da Listagem e Filtros) | O carregamento da listagem principal de eventos e a aplicação de filtros devem responder em até 2 segundos sob carga típica de acesso da comunidade do CI/UFPB (quantificação de carga típica: [a preencher]). | Should | [RNF-004.md](requisitos/RNF-004.md) |
| RNF-005 | Confiabilidade (Persistência e Resiliência na Entrega de E-mails) | O serviço de disparo de notificações deve garantir persistência das mensagens pendentes e retentativa automática com registro de falha em caso de indisponibilidade temporária do servidor de e-mail. | Should | [RNF-005.md](requisitos/RNF-005.md) |
| RNF-006 | Manutenibilidade (Integração Modular com o Aquário) | O módulo Cardume deve ser estruturado de forma modular e desacoplada, seguindo arquitetura, convenções de código e diretrizes de contribuição do repositório do Aquário UFPB. | Must | [RNF-006.md](requisitos/RNF-006.md) |
| RNF-007 | Segurança (Validação de Links Externos e Aviso de Redirecionamento) | Validar sintaxe e protocolo seguro das URLs de inscrição externa (bloqueando esquemas inseguros) e exibir aviso explícito antes de redirecionar para domínios fora do Aquário UFPB. | Must | [RNF-007.md](requisitos/RNF-007.md) |

## Critério de priorização
Foi adotada a técnica **MoSCoW** (*Must*, *Should*, *Could*, *Won't*):
- Na revisão entre a 2ª e a 3ª versão da especificação, `RF-013` (Visualização de Eventos Encerrados) foi classificado como **Must** porque o arquivamento por término do evento é automático (`RN-007`), e `RF-007` (Acesso a Link Externo de Inscrição) passou de *Must* para **Should** por tratar de um campo opcional no cadastro.
- Justificativa detalhada dos demais itens: [a preencher].

## Checklist de qualidade
- [x] Cada requisito possui ID único, origem, prioridade e status
- [x] Cada RF descreve comportamento observável do sistema
- [ ] Cada RNF apresenta condição e medida de verificação
- [x] Regras de negócio não estão confundidas com RF/RNF
- [ ] Conflitos, dependências e exceções estão explícitos
- [ ] Requisitos críticos possuem justificativa de prioridade
