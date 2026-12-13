# 1. Visão e contexto do produto

## 1.1 Problema e motivação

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

O módulo **Cardume** (Central de Eventos do CI no Aquário UFPB) surge dentro da plataforma Aquário UFPB com o objetivo de centralizar a publicação, a descoberta e a busca por eventos acadêmicos e tecnológicos do Centro de Informática, garantindo a governança do conteúdo por meio de validação conduzida pelos próprios grupos/organizações responsáveis e estimulando o engajamento via demonstração de interesse e notificações por e-mail institucional.

### Declaração de posição do produto
- **Para:** Alunos e organizadores de iniciativas acadêmicas do Centro de Informática da UFPB;
- **Que:** Sofrem com a perda de prazos e a falta de visibilidade sobre palestras, workshops e cursos devido à dispersão de canais;
- **A Central de Eventos do Aquário UFPB (Cardume):** É uma extensão integrada à plataforma oficial de serviços do CI;
- **Que:** Centraliza a publicação, curadoria distribuída, busca, demonstração de interesse e notificação de eventos acadêmicos;
- **Diferente de:** Grupos de WhatsApp/Telegram ou perfis dispersos no Instagram;
- **Nosso produto:** Proporciona autenticação unificada via e-mail institucional, validação oficial pelas próprias organizações responsáveis e canal estruturado de comunicação com o aluno.

## 1.3 Interessados e perfis de usuário

| Interessado | Descrição e papel no projeto | Necessidade / Principais interesses e expectativas | Participação na elicitação/validação |
|---|---|---|---|
| Alunos do CI (Usuários Finais) | Discentes dos cursos de graduação e pós-graduação do CI. | Descobrir eventos com facilidade, filtrar por interesse, registrar intenção de presença ("Tenho interesse"), obter links de inscrição e receber notificações por e-mail institucional. | ENT-001 / [validação a preencher] |
| Organizadores de Eventos (Grupos, Labs, Extensão) | Projetos, laboratórios de pesquisa, ligas acadêmicas, CA e empresas juniores. | Canal com alcance direto para divulgação de iniciativas, autonomia para validar propostas de eventos associadas ao seu grupo e controle de informações. | ENT-001 / [validação a preencher] |
| Equipe Mantenedora do Aquário UFPB | Administradores e desenvolvedores da plataforma institucional Aquário. | Manter a coerência arquitetural do sistema, garantir a segurança dos dados, reaproveitar a autenticação via e-mail acadêmico e evitar spam/conteúdo falso. | [a preencher] |
| Equipe de Desenvolvimento / Engenharia de Software | Desenvolvedores e analistas de requisitos responsáveis pelo novo módulo. | Compreender regras de negócio, modelar casos de uso claros, implementar interfaces intuitivas e validar a entrega contínua com os usuários. | BRS-001 / [validação a preencher] |
| Coordenações e Direção do CI / UFPB | Gestão acadêmica e administrativa da unidade. | Fortalecer a integração da comunidade acadêmica, incentivar a extensão universitária e certificar a conformidade com as normas institucionais. | [a preencher] |

## 1.4 Perspectiva do produto

**Incluído:**
- **Autenticação Unificada:** Acesso via credenciais acadêmicas (e-mail institucional) já existentes no Aquário UFPB.
- **Proposta Colaborativa de Eventos:** Qualquer discente/usuário autenticado pode submeter uma proposta de evento informando título, descrição, categoria, data e horário de início e término, local, entidade responsável (grupo, projeto, laboratório ou organização cadastrada), informações adicionais e link externo opcional para inscrição (ex.: Google Forms).
- **Fluxo de Validação Descentralizado:** O grupo/laboratório selecionado no momento da submissão valida (aprova ou rejeita mediante justificativa) a legitimidade da atividade antes da publicação na vitrine oficial.
- **Consulta, Filtragem e Histórico:** Listagem de eventos aprovados, busca por nome, filtros por data, categoria/tipo e grupo organizador, visualização de detalhes, edição, cancelamento e consulta de eventos encerrados.
- **Interação e Engajamento:** Mecanismo "Tenho interesse" para acompanhar a adesão da comunidade e redirecionamento seguro para link externo de inscrição.
- **Notificações:** Alertas por e-mail acadêmico (mediante opt-in explícito conforme LGPD) sobre novos eventos publicados, lembretes de atividades com interesse marcado e avisos de alterações críticas ou cancelamento.
- **Gestão de Grupos e Gestores:** Cadastro de grupos/organizações do CI e vínculo de gestores/representantes responsáveis.

### Diagrama de contexto

```mermaid
flowchart TB
    Email["Provedor de E-mail Acadêmico (UFPB / Sigaa)"]
    Aluno["Aluno do CI (Consumidor / Proponente)"]
    Central["Central de Eventos - Cardume (Aquário UFPB)"]
    Grupo["Organização / Grupo (Gestores / Representantes)"]
    Externa["Plataforma Externa de Inscrição (ex.: Google Forms)"]

    Central -->|"Envio de notificações de eventos e lembretes"| Email
    Email <-->|"Autenticação e validação de conta"| Central
    Aluno <-->|"Submete proposta de evento; Consulta eventos; Marca 'Tenho interesse'; Gerencia preferências"| Central
    Central <-->|"Recebe pendência de validação; Aprova ou rejeita publicação"| Grupo
    Central -->|"Redirecionamento para formulário"| Externa
```

**Detalhamento das fronteiras:**
1. **Aluno do CI ↔ Central de Eventos:** Consulta calendário/listagem, propõe novos eventos, marca interesse em atividades e gerencia preferências de alerta.
2. **Organização/Grupo ↔ Central de Eventos:** Analisa solicitações pendentes vinculadas à sua sigla/laboratório e decide pela aprovação ou reprovação oficial (além de gerenciar/editar/cancelar eventos do grupo).
3. **Central de Eventos ↔ Provedor de E-mail / Aquário Auth:** Reaproveita a sessão do aluno para autenticar ações e dispara comunicados assíncronos.
4. **Central de Eventos → Plataformas Externas:** Exibe e redireciona os interessados aos links de inscrição fornecidos pelos organizadores.

**Excluído:** [a preencher — observação do contexto: a gestão do formulário de inscrição propriamente dito ocorre em plataformas externas como Google Forms por redirecionamento; demais exclusões de escopo a preencher]

## 1.5 Descrição dos usuários do produto

- **Aluno do CI / Usuário Autenticado (Consumidor e Proponente):** Discentes de graduação e pós-graduação do CI autenticados via e-mail acadêmico da UFPB integrado ao Aquário UFPB. Podem consultar e filtrar eventos aprovados e encerrados, visualizar detalhes, acessar links externos de inscrição, marcar/desmarcar interesse ("Tenho interesse"), configurar preferências de notificação por e-mail e submeter propostas de eventos (atuando como autores da proposta, podendo editar propostas — sujeitas à regra de revalidação em campos críticos — ou cancelar propostas enquanto estiverem pendentes de validação). *(Pendência de revisão: definir se visitantes sem login podem realizar a consulta pública de eventos).*
- **Gestor / Representante de Grupo (Organizador):** Usuários autenticados previamente vinculados a um grupo, projeto, laboratório, liga acadêmica, CA ou organização cadastrada no Aquário UFPB. Possuem acesso ao painel de moderação para aprovar ou rejeitar (com justificativa obrigatória) propostas pendentes associadas à sua entidade, além de autoridade administrativa para editar diretamente eventos aprovados sem nova fila de validação ou cancelá-los.
- **Administrador da Plataforma Aquário UFPB / Coordenador de Grupo:** Perfil responsável por cadastrar grupos e organizações do CI na plataforma e vincular ou desvincular usuários autenticados como gestores/representantes responsáveis por cada entidade (`RF-014`).

## 1.6 Glossário
| Termo | Definição |
|---|---|
| [a preencher] | [a preencher] |
