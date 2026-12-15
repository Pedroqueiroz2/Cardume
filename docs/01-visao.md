# 1. Visão e contexto do produto

## 1.1 Problema e motivação

Este documento especifica o produto e o comportamento esperado do módulo Cardume. A implementação de backend e dos serviços técnicos externos não integra a entrega atual da disciplina.

### Contexto e situação atual
No Centro de Informática (CI) da Universidade Federal da Paraíba (UFPB), a plataforma **Aquário UFPB** (https://www.aquarioufpb.com/) reúne diversas funcionalidades úteis para a comunidade acadêmica e é amplamente utilizada pelos estudantes, mas possui uma lacuna funcional: a centralização de eventos.

Rotineiramente ocorrem diversas atividades extracurriculares, acadêmicas e de integração — tais como palestras, minicursos, workshops, ações de extensão, maratonas de programação, reuniões de grupos de pesquisa e eventos estudantis. No entanto, a divulgação dessas iniciativas encontra-se fragmentada em múltiplos canais informais ou dispersos (grupos de mensagens, redes sociais de laboratórios isolados, cartazes físicos e murais digitais não unificados).

### Declaração do problema
- **O problema de:** dispersão e falta de centralização na divulgação das atividades e eventos acadêmicos;
- **Afeta:** os discentes do CI, organizadores de eventos (laboratórios, projetos de extensão, centros acadêmicos e grupos de estudo) e os mantenedores da plataforma Aquário UFPB;
- **Cujo impacto é:** perda de oportunidades de capacitação e horas complementares pelos alunos, baixa adesão a iniciativas relevantes promovidas no centro e retrabalho contínuo na divulgação por parte dos organizadores;
- **Uma solução de sucesso seria:** integrar ao ecossistema existente do Aquário UFPB um módulo centralizado de eventos com fluxo colaborativo de submissão, curadoria/validação pelos grupos organizadores e canais de notificação aos interessados.

### Evidências levantadas na elicitação
A partir das entrevistas semiestruturadas com discentes e lideranças estudantis do CI (`ENT-001`), foram identificados três problemas principais:
1. **Fragmentação da divulgação:** a comunicação ocorre de forma dispersa entre redes sociais e grupos de WhatsApp, fazendo com que estudantes — especialmente dos períodos iniciais — percam palestras e workshops por não participarem dos canais específicos de cada grupo.
2. **Ruído e perda de prazos:** anúncios genéricos por e-mail frequentemente passam despercebidos, gerando demanda por um mecanismo de demonstração de interesse e lembretes direcionados.
3. **Dificuldade de alcance e conflito de agendas:** organizadores de ligas e laboratórios enfrentam dificuldade para atingir estudantes fora de seus círculos habituais e visualizar eventos já agendados por outras entidades.

## 1.2 Objetivos e resultados esperados

O módulo **Cardume** (Central de Eventos do CI no Aquário UFPB) surge dentro da plataforma Aquário UFPB com o objetivo de centralizar a publicação, a descoberta (em lista e calendário) e a busca por eventos acadêmicos e tecnológicos do Centro de Informática, garantindo a governança do conteúdo por meio de validação conduzida pelos próprios grupos/organizações responsáveis e estimulando o engajamento via demonstração de interesse e notificações por e-mail institucional.

### Declaração de posição do produto
- **Para:** Alunos e organizadores de iniciativas acadêmicas do Centro de Informática da UFPB;
- **Que:** Sofrem com a perda de prazos e a falta de visibilidade sobre palestras, workshops e cursos devido à dispersão de canais;
- **A Central de Eventos do Aquário UFPB (Cardume):** É uma extensão integrada à plataforma oficial de serviços do CI;
- **Que:** Centraliza a publicação, curadoria distribuída, busca, visualização em calendário, demonstração de interesse e notificação de eventos acadêmicos;
- **Diferente de:** Grupos de WhatsApp/Telegram ou perfis dispersos no Instagram;
- **Nosso produto:** Proporciona consulta pública aberta, autenticação unificada via e-mail institucional para interações, validação oficial pelas próprias organizações responsáveis e canal estruturado de comunicação com o aluno.

## 1.3 Interessados e perfis de usuário

| Interessado                                        | Descrição e papel no projeto                                                  | Necessidade / Principais interesses e expectativas                                                                                                                                                                | Participação na elicitação/validação                                                                                                                                             |
| -------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Alunos do CI (Usuários Finais)                     | Discentes dos cursos de graduação e pós-graduação do CI.                      | Descobrir eventos com facilidade (lista/calendário), filtrar por interesse, registrar intenção de presença ("Tenho interesse"), obter links seguros de inscrição e receber notificações por e-mail institucional. | ENT-001 / (entrevistas semiestruturadas com discentes do CI) / Validação via questionários, protótipo (Figma) e testes de análise de protocolo (Think Aloud)                     |
| Organizadores de Eventos (Grupos, Labs, Extensão)  | Projetos, laboratórios de pesquisa, ligas acadêmicas, CA e empresas juniores. | Canal com alcance direto para divulgação de iniciativas, autonomia para validar propostas associadas ao seu grupo, visualizar interessados dos seus eventos e controlar informações publicadas.                   | ENT-001 / (entrevistas com lideranças das entidades CortechX, TAIL, ARIA e LAVID) / Validação via Workshop de Requisitos, sessão JAD e testes com protótipo                      |
| Equipe Mantenedora do Aquário UFPB                 | Administradores e desenvolvedores da plataforma institucional Aquário.        | Manter a coerência arquitetural do sistema, garantir a segurança dos dados, reaproveitar a autenticação via e-mail acadêmico, auditar ações críticas e evitar spam/conteúdo falso.                                | Análise documental (arquitetura e diretrizes de contribuição do Aquário UFPB) / Validação técnica via Workshop de Requisitos                                                     |
| Equipe de Desenvolvimento / Engenharia de Software | Desenvolvedores e analistas de requisitos responsáveis pelo novo módulo.      | Compreender regras de negócio, modelar casos de uso claros, implementar interfaces intuitivas e validar a entrega contínua com os usuários.                                                                       | BRS-001 / (sessão de brainstorming via Google Meet), modelagem de Casos de Uso e Revisão de Requisitos (ii.1 / ii.2) / Validação contínua via prototipagem e entregas por sprint |
| Coordenações e Direção do CI / UFPB                | Gestão acadêmica e administrativa da unidade.                                 | Fortalecer a integração da comunidade acadêmica, incentivar a extensão universitária e certificar a conformidade com as normas institucionais e LGPD.                                                             | Leitura de documentos institucionais (regulamentos de extensão, cômputo de horas e normas da UFPB/LGPD) / Validação institucional e alinhamento de governança do escopo          |

## 1.4 Perspectiva do produto

**Incluído:**
- **Consulta Pública de Eventos (Lista, Calendário e Histórico):** Acesso público sem necessidade de login à listagem cronológica, visualização em calendário (`RF-001`), busca e filtros (`RF-002`), detalhes do evento (`RF-003`), redirecionamento seguro `HTTPS` para inscrição externa (`RF-007`) e histórico de eventos encerrados (`RF-013`).
- **Autenticação Unificada:** Acesso às ações interativas e administrativas via credenciais acadêmicas (e-mail institucional) já existentes no Aquário UFPB (`RNF-001`).
- **Proposta Colaborativa e Acompanhamento ("Minhas Propostas"):** Qualquer usuário autenticado pode submeter propostas de eventos vinculadas a grupos com gestor ativo (respeitando o limite anti-spam de até 5 propostas pendentes simultâneas) e acompanhar o status e eventuais justificativas de rejeição em "Minhas Propostas" (`RF-004`, `RF-015`).
- **Fluxo de Validação Descentralizado e Revalidação:** Gestores do grupo responsável aprovam ou rejeitam (com justificativa obrigatória) propostas pendentes (`RF-005`). Qualquer edição posterior feita pelo autor em evento aprovado exige nova validação do gestor (`RF-011`, `RN-006`).
- **Interação e Engajamento:** Mecanismo "Tenho interesse" com exibição pública da contagem total e visualização da lista de interessados restrita aos gestores do grupo organizador (`RF-006`).
- **Notificações Opt-In (LGPD):** Dois controles independentes (desativados por padrão) para alertas de novos eventos aprovados e lembretes (padrão de 24h antes do início), além de avisos transacionais sobre decisões de propostas, alterações críticas e cancelamentos (`RF-008` a `RF-012`).
- **Gestão de Grupos, Gestores e Auditoria:** Cadastro de grupos/organizações, vínculo de gestores responsáveis (`RF-014`) e registro de auditoria das operações administrativas (`RNF-002`).

### Diagrama de contexto

![Diagrama de contexto](diagramas/diagrama_contexto.svg)

**Detalhamento das fronteiras:**
1. **Visitante / Aluno do CI ↔ Central de Eventos:** Visitantes consultam publicamente a vitrine (lista, calendário e encerrados) e links externos de inscrição; alunos autenticados submetem propostas, acompanham "Minhas Propostas", marcam interesse e configuram preferências de alerta.
2. **Organização/Grupo ↔ Central de Eventos:** Gestores vinculados analisam solicitações pendentes do seu grupo, decidem pela aprovação ou rejeição oficial, editam ou cancelam eventos do grupo e consultam a lista de interessados de seus eventos.
3. **Central de Eventos ↔ Provedor de E-mail / Aquário Auth:** Reaproveita a sessão institucional do Aquário UFPB para autenticar ações e dispara comunicados assíncronos.
4. **Central de Eventos → Plataformas Externas:** Valida URLs `HTTPS`, exibe aviso explícito de saída do domínio do Aquário e redireciona os usuários aos formulários externos de inscrição.

**Excluído (fora do escopo do MVP):**
- **Gestão interna de inscrições, listas de presença e emissão de certificados:** o Cardume apenas redireciona o usuário para a plataforma externa informada pelo organizador (ex.: Google Forms, Sympla, SIGAA).
- **Detecção ou bloqueio automático de conflito de agendas (choque de data/horário/local) no cadastro:** a visibilidade entre agendas de diferentes grupos no MVP é atendida pela visualização unificada em calendário (`RF-001`), ficando alertas automáticos de colisão de salas/horários para evoluções futuras (`DEC-004`).
- **Reenvio da mesma proposta após rejeição:** o status `Rejeitado` é final para registro histórico; caso deseje corrigir e submeter novamente, o usuário cadastra uma nova proposta (`DEC-002`).

## 1.5 Descrição dos usuários do produto

- **Visitante (Não Autenticado):** Qualquer pessoa que acesse o módulo Cardume sem sessão iniciada no Aquário UFPB. Pode consultar a listagem e o calendário de eventos aprovados (`RF-001`), buscar e filtrar eventos (`RF-002`), visualizar detalhes e contagem de interessados (`RF-003`), acessar links externos de inscrição (`RF-007`) e consultar o histórico de eventos encerrados (`RF-013`).
- **Aluno do CI / Usuário Autenticado (Consumidor e Proponente):** Discentes e membros da comunidade acadêmica autenticados via e-mail institucional da UFPB integrado ao Aquário UFPB. Além das permissões de visitante, podem marcar/desmarcar interesse em eventos ativos (`RF-006`), configurar separadamente preferências de e-mail para novos eventos e lembretes (`RF-008`), submeter propostas de eventos até o limite de 5 pendentes simultâneas (`RF-004`, `RN-008`), acompanhar suas submissões em "Minhas Propostas" (`RF-015`), editar eventos dos quais são autores mediante revalidação (`RF-011`) e cancelar propostas próprias enquanto pendentes (`RF-012`).
- **Gestor / Representante de Grupo (Organizador):** Usuários autenticados vinculados formalmente a um grupo, projeto, laboratório, liga acadêmica, CA ou organização cadastrada. Podem aprovar ou rejeitar (com justificativa obrigatória) propostas pendentes associadas à sua entidade (`RF-005`), editar qualquer dado de eventos do seu grupo diretamente sem revalidação (`RF-011`), cancelar eventos do grupo (`RF-012`) e visualizar a lista de usuários interessados nos eventos da sua entidade (`RF-006`).
- **Administrador da Plataforma Aquário UFPB:** Perfil administrativo responsável por cadastrar grupos e organizações do CI na plataforma e vincular ou desvincular usuários autenticados como gestores/representantes responsáveis por cada entidade (`RF-014`). A expressão “coordenador de grupo” pode identificar uma função organizacional, mas não cria um papel RBAC próprio; o usuário só exerce a administração quando sua conta possuir explicitamente o papel `Administrador`.

## 1.6 Glossário
| Termo                                         | Definição                                                                                                                                                                          |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Aquário UFPB                                  | Plataforma web institucional colaborativa de serviços e informações voltada à comunidade do Centro de Informática (CI) da UFPB.                                                    |
| Cardume                                       | Módulo integrado ao Aquário UFPB dedicado à centralização, curadoria, divulgação e descoberta de eventos do CI.                                                                    |
| Proposta de Evento                            | Submissão inicial cadastrada por um usuário autenticado, que permanece com status `Pendente de Validação` e oculta da vitrine pública até deliberação do grupo responsável.        |
| Vitrine Oficial                               | Página principal pública do Cardume (em modo lista e calendário) que exibe exclusivamente os eventos com status `Aprovado` e ainda não encerrados.                                 |
| Grupo / Organização Responsável               | Entidade oficial do CI cadastrada no Aquário UFPB (laboratório, liga acadêmica, projeto de extensão, centro acadêmico, empresa júnior ou grupo de pesquisa) associada a um evento. |
| Gestor de Grupo                               | Usuário autenticado formalmente vinculado a um grupo/organização, com permissão de RBAC para moderar, editar diretamente e cancelar eventos daquela entidade.                      |
| Coordenador de Grupo                          | Denominação funcional usada fora da matriz RBAC. Não concede permissões administrativas; somente uma conta também atribuída ao papel `Administrador` pode gerenciar grupos e vínculos. |
| Alteração Crítica                             | Mudança nos campos de data, horário de início, horário de término, local ou link externo de inscrição de um evento, que dispara notificação por e-mail aos interessados.           |
| Demonstração de Interesse ("Tenho interesse") | Marcação voluntária de intenção de participação feita por um usuário autenticado em um evento aprovado e não encerrado (distinta da inscrição formal em formulário externo).       |
| Opt-In (LGPD)                                 | Política de consentimento explícito segundo a qual o envio de notificações de novos eventos e lembretes inicia desativado por padrão, exigindo ativação voluntária pelo titular.   |
