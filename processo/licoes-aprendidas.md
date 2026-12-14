# Reflexão coletiva e lições aprendidas

**Marco:** Marco II — Consolidação do SRS e Prototipação  
**Data:** 13/12/2026

1. **Qual foi a decisão mais difícil tomada coletivamente? Como foi resolvida?**  
   Definir o equilíbrio entre abertura de divulgação e governança institucional — especialmente em dois pontos: (a) tornar a consulta à vitrine pública sem login (`DEC-001`), revertendo a tela inicial de login do protótipo de baixa fidelidade para não barrar calouros e links compartilhados; e (b) exigir revalidação pelo gestor para qualquer edição feita pelo autor após aprovação (`DEC-003`), evitando descaracterização de eventos já chancelados por grupos/laboratórios. Ambas foram resolvidas em discussão técnica coletiva, avaliando riscos de governança vs. usabilidade e registrando as decisões em `processo/decisoes.md`.

2. **Que problema concreto de comunicação ou integração ocorreu? Como foi tratado?**  
   Dois problemas concretos ocorreram na reta final do marco: (1) inicialmente o projeto estava sendo estruturado fora do template oficial da disciplina, exigindo migração e adaptação para a estrutura exigida pela professora (`91bc4a0`); e (2) alterações feitas em branches paralelas (como `docs/link-prototipo`, com atualizações de `02-elicitacao.md` e `06-interfaces.md`) demoraram a ser mergeadas na `main` e geraram divergência temporária entre o status de validação da tabela de interfaces e o arquivo `07-validacao.md` ainda em branco. O tratamento envolveu uma varredura completa do repositório, merge do PR #5 e revisão cruzada (`REV-006`) para realinhar todos os artefatos.

3. **Que contribuição de outro integrante melhorou o resultado?**  
   A consolidação sistemática das inconsistências (`INC-001`–`INC-013`), decisões (`DEC-001`–`DEC-008`), diagramas em SVG e capturas individuais do protótipo feita por João Guilherme elevou fortemente a testabilidade e a apresentação visual do SRS; a implementação rápida do protótipo navegável com identidade do Aquário UFPB e visualização em calendário por Marquison tornou tangíveis as decisões de escopo; a organização da equipe e modelagem por Kayke fecharam a base dos casos de uso e `EQUIPE.md`; e as validações/alinhamentos conduzidos por Anna Lívia e Pedro Henrique ajudaram a expor e corrigir lacunas antes da entrega.

4. **Que prática de trabalho será modificada no próximo marco?**  
   (1) Adotar Pull Requests pequenos e mergeados no mesmo dia, evitando trabalho paralelo acumulado em branches sem revisão; (2) vincular issues reais do GitHub às inconsistências/decisões desde o momento em que surgem; e (3) agendar com antecedência as sessões formais de teste de tarefas (`VAL-004`) com participantes externos e registro de consentimento, evitando concentrar validação na véspera da entrega.

## Melhorias verificáveis
| Ação | Responsável | Prazo | Como verificar |
|---|---|---|---|
| Executar validação de tarefas (`VAL-004`) com 3 a 5 usuários do perfil-alvo no `frontend-cardume` e registrar resultados reais, limitações e consentimento. | Anna Livia Cavalcante e equipe | Antes da entrega final | `docs/07-validacao.md` atualizado com métricas reais das tarefas `T1`–`T5` e evidências anonimizadas; evidências propagadas aos RFs e estados de UI correspondentes. **Concluído em 14/12/2026** (5 participantes, `REV-007`). |
| Abrir issues rastreáveis no GitHub para futuras mudanças/inconsistências desde a identificação, evitando consolidá-las apenas em commits diretos. | João Guilherme Santos e equipe | Próximo marco | Cada nova decisão/mudança em `processo/` e `docs/08-rastreabilidade.md` vinculada a uma issue/PR aberta no GitHub. |
| Garantir contribuições individuais de todos os integrantes no repositório oficial, publicar as tags dos marcos e confirmar o acesso da professora. | Yuri Marinho, Marquison de Sousa e Pedro Henrique Cavalcanti | Antes da entrega final | Histórico `git shortlog` com commits/PRs de todos os 6 integrantes, tags (`marco-1`, `marco-2`, `marco-final`) publicadas e confirmação de acesso da docente ao repositório privado. |

> Evitar avaliações pessoais ou atribuição de culpa. A autoavaliação individual e a avaliação entre pares devem ser coletadas confidencialmente fora deste repositório.
