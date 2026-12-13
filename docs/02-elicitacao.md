# 2. Elicitação e análise de necessidades

O processo de elicitação de requisitos foi planejado ao longo do ciclo de descoberta e concepção: **Entender o Problema → Pensar na Solução → Definir Requisitos → Criar o Protótipo → Especificar → Testar**.

## Plano
| ID | Técnica | Apropriada? | Momento / Fase | Objetivo / Resultado esperado | Interessados / Participantes | Método de execução | Data prevista | Responsáveis |
|---|---|---|---|---|---|---|---|---|
| ENT-001 | Entrevistas | Sim | Início do projeto (Entender o problema) | Identificar necessidades, dificuldades, dores reais e requisitos preliminares do sistema. | Alunos, participantes de grupos e responsáveis pelo Aquário. | Conversas semiestruturadas sobre rotinas de divulgação atuais e expectativas para a nova funcionalidade. | [a preencher] | [a preencher] |
| DOC-001 | Leitura de Documentos | Parcialmente | Levantamento de requisitos | Identificar regras de negócio institucionais e restrições técnicas que o sistema deverá respeitar. | Equipe de desenvolvimento. | Análise de regulamentos da UFPB e documentação de arquitetura do Aquário (extensão, cômputo de horas, atividades acadêmicas, termos de uso). | [a preencher] | [a preencher] |
| QUE-001 | Questionários | Sim | Levantamento e validação quantitativa | Identificar padrões nas necessidades dos alunos e priorizar/validar funcionalidades (ex.: adesão a notificações e botão "Tenho interesse"). | Amostra ampla de alunos do CI. | Aplicação de formulários online de múltipla escolha e escala Likert distribuídos em canais do CI. | [a preencher] | [a preencher] |
| BRS-001 | Brainstorming | Sim | Após identificação do problema (Pensar na solução) | Gerar alternativas criativas para o fluxo de submissão/validação e definir ideias iniciais para o sistema e seu protótipo. | Equipe de desenvolvimento e, se necessário, representantes de usuários. | Reuniões / dinâmica de geração aberta de ideias focada na superação dos gargalos de validação e exibição. | [a preencher] | [a preencher] |
| WRK-001 | Workshop de Requisitos | Sim | Conclusão do levantamento inicial | Obter requisitos claros, entendimento comum e consenso formalizado sobre regras de negócio e limites de escopo. | Equipe de desenvolvimento, responsáveis pelo Aquário, alunos e representantes dos grupos. | Reunião/sessão colaborativa estruturada focada em resolver questões de papéis (quem cria, quem aprova/valida, quem edita e quem cancela). | [a preencher] | [a preencher] |
| PRO-001 | Prototipagem | Sim | Definição e validação da solução | Validar visualmente a ideia e fluxos de navegação, antecipar problemas de usabilidade e melhorar a solução antes da implementação. | Equipe de desenvolvimento e usuários. | Construção de versões iniciais das telas, wireframes interativos e protótipos de média fidelidade (Figma) navegáveis. | [a preencher] | [a preencher] |
| CSU-001 | Casos de Uso | Sim | Pós-levantamento (Especificação formal) | Documentar de forma clara, formal e inequívoca o comportamento funcional esperado do sistema para implementação. | Equipe de desenvolvimento e analistas de requisitos. | Descrição textual padronizada das interações e cenários principais e alternativos (ex.: "Cadastrar evento", "Validar evento", "Demonstrar interesse"). | [a preencher] | [a preencher] |
| APR-001 | Análise de Protocolo | Parcialmente | Avaliação com protótipo (Testes) | Identificar problemas de compreensão, ambiguidades de terminologia, atritos visuais e dificuldades de usabilidade na interface. | Alunos e organizadores de eventos. | Sessões de *Think Aloud* (pedir que usuários realizem tarefas pré-definidas no protótipo explicando em voz alta o que pensam e as dificuldades encontradas). | [a preencher] | [a preencher] |
| CSO-001 | Card Sorting | Parcialmente | Organização da interface / arquitetura de informação | Definir categorias, menus, taxonomia, filtros e organização das informações de acordo com a percepção dos usuários. | Principalmente alunos do CI. | Agrupamento de informações ou categorias temáticas de eventos (palestras, minicursos, editais, competições) pelos usuários da forma que consideram mais lógica. | [a preencher] | [a preencher] |
| JAD-001 | JAD (*Joint Application Design*) | Parcialmente | Definição detalhada e validação/fechamento de requisitos | Chegar a um consenso formalizado sobre requisitos, regras do sistema e modelos de dados, reduzindo retrabalho antes do desenvolvimento. | Equipe de desenvolvimento, mantenedores/responsáveis pelo Aquário, representantes/líderes dos grupos e alunos. | Sessão/oficina estruturada com facilitador neutro e pauta técnica para discutir e tomar decisões sobre o funcionamento do sistema. | [a preencher] | [a preencher] |

## Evidências executadas
| ID | Técnica realizada | Data | Evidência | Descobertas | Requisitos/decisões originados |
|---|---|---|---|---|---|
| ENT-001 | Entrevistas semiestruturadas | [a preencher] | Entrevistas realizadas com dois discentes de Ciência de Dados e Inteligência Artificial (CI/UFPB) com atuação em projetos e lideranças estudantis: **Wesley Vieira** (cofundador da liga CortechX, diretor de dados na TAIL e pesquisador no laboratório ARIA) e **Carlos Vitor** (fundador e conselheiro da CortechX, diretor na TAIL e engenheiro no LAVID). Arquivo/registro: [a preencher] | 1. Fragmentação da divulgação entre redes sociais e grupos de WhatsApp;<br>2. Ruído em anúncios genéricos por e-mail e perda de prazos;<br>3. Dificuldade de alcance fora dos círculos habituais e conflito de agendas entre entidades do CI. | RF-001 a RF-014, RNF-001 a RNF-007, RN-001 a RN-007 (consolidados em conjunto com BRS-001) |
| BRS-001 | Sessão de Brainstorming (via Google Meet) | [a preencher] | Reunião conduzida pela equipe do projeto via Google Meet a partir dos relatos das entrevistas. Ata/registro: [a preencher] | Consolidação das funcionalidades de vitrine centralizada, submissão por usuários autenticados, curadoria/validação pelos grupos responsáveis, demonstração de interesse e notificações por e-mail institucional. | RF-001 a RF-014, RNF-001 a RNF-007, RN-001 a RN-007 |

### Roteiro da entrevista semiestruturada (`ENT-001`)
1. Você pode se apresentar e contar de quais grupos do CI participa?
2. Como você costuma descobrir os eventos que acontecem no CI?
3. Você já perdeu algum evento porque não ficou sabendo a tempo? Como foi?
4. Quando quer encontrar eventos futuros, onde costuma procurar?
5. Você já organizou algum evento? Quais dificuldades enfrentou?
6. Como você percebe a comunicação entre os diferentes grupos do CI?
7. O que você mudaria na forma como os eventos são divulgados atualmente?
8. Tem alguma experiência ou dificuldade com eventos que gostaria de compartilhar?

## Necessidades, conflitos e dúvidas

### Necessidades identificadas
- **Centralização da descoberta de eventos** (`ENT-001`): estudantes — especialmente dos períodos iniciais — perdem palestras e workshops por não participarem dos canais específicos (WhatsApp/redes sociais) de cada grupo ou laboratório.
- **Demonstração de interesse e lembretes direcionados** (`ENT-001`): e-mails genéricos passam despercebidos, gerando perda de prazos e necessidade de alertas opt-in direcionados.
- **Ampliação de alcance e visibilidade de agendas entre grupos** (`ENT-001`): organizadores enfrentam dificuldade para divulgar eventos fora de seus círculos habituais e para enxergar eventos já agendados por outras entidades.
- **Governança descentralizada das publicações** (`ENT-001` / `BRS-001`): necessidade de permitir submissão colaborativa pelos alunos, mas garantindo que apenas eventos validados pelos respectivos grupos/organizações sejam publicados oficialmente.

### Conflitos, lacunas e dúvidas em aberto (identificados na revisão dos requisitos)
- **Conflito de agendas (lacuna em relação a `ENT-001`):** o problema 3 das entrevistas aponta conflito de agendas entre grupos, mas `RF-001` e `RF-002` apenas listam e filtram eventos (a visualização em calendário aparece em `RI-009`, sem requisito funcional explícito de aviso de conflito de horário/local no cadastro). Encaminhamento: [a preencher].
- **Permissão de edição pelo autor (`RF-011` × `RN-003` × `RN-006`):** `RF-011` afirma que o autor pode editar o evento, enquanto `RN-003` diz que ele mantém permissão apenas para solicitar edições; além disso, falta explicitar a aplicação direta de edições em campos não críticos e o momento do envio da notificação de alteração crítica (após revalidação). Encaminhamento: [a preencher].
- **Consulta pública vs. autenticada (`RF-001`–`RF-003` × `RNF-001` × `RN-001`):** não está explícito se visitantes sem login podem consultar a vitrine de eventos. Encaminhamento: [a preencher].
- **Granularidade das preferências de notificação (`RF-008` × `RI-019`):** `RF-008` descreve uma preferência geral, enquanto `RI-019` prevê dois controles separados ("novos eventos" e "lembretes de eventos de interesse"). Encaminhamento: [a preencher].
- **Demais inconsistências e lacunas (spam/limite de propostas, grupos sem gestor vinculado, privacidade LGPD da lista de interessados, auditoria, protocolo HTTPS em `RNF-007`, métrica de carga em `RNF-004` e antecedência padrão em `RF-010`):** detalhadas na seção de problemas encontrados em [08-rastreabilidade.md](08-rastreabilidade.md).

**Atenção:** diferenciar técnicas planejadas de técnicas efetivamente executadas. Não anexar entrevistas com dados pessoais sem consentimento e controle de acesso.
