# VAL-004: Roteiro e registro das sessões de teste de tarefas

**Protótipo:** [frontend-cardume](https://github.com/Marquison/frontend-cardume) (alta fidelidade, com perfil Visitante)
**Facilitador:** Marquison de Sousa · **Data:** 14/12/2026
**Participantes:** 5 discentes do Centro de Informática (CI/UFPB), anonimizados como `P1`–`P5`. Os nomes e as mensagens originais não são publicados (Regra 9 do `README.md`).
**Coleta:** sessões individuais; as respostas e sugestões foram enviadas pelos participantes por mensagem (WhatsApp) e consolidadas neste registro.

## Consentimento (lido antes da sessão)
> "Estamos testando um protótipo para a disciplina de Especificação de Requisitos. Quem está sendo avaliado é o sistema, não você. Não vamos gravar nada nem anotar seu nome: você aparece só como P1, P2... Pode parar quando quiser. Tudo bem participar? Enquanto usa, tente pensar em voz alta."

## Tarefas
| Tarefa | Enunciado lido ao participante                                                                                                                        | Perfil                 | Conclui quando…                                         | Requisitos     |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------- | -------------- |
| T1     | "Encontre os eventos da liga **TAIL** usando a busca ou os filtros e depois veja-os no **calendário**."                                               | Visitante (sem login)  | filtra por TAIL e abre a aba Calendário                 | RF-001, RF-002 |
| T2     | "Volte e entre como **Aluno**. Abra o evento **Introdução a Machine Learning na prática**, diga quantas pessoas têm interesse e vá para a inscrição." | Aluno                  | diz "42" e chega ao aviso "Você está saindo do Aquário" | RF-003, RF-007 |
| T3     | "Proponha um evento da sua escolha. Tente enviar **sem o título** primeiro. Depois corrija, envie e encontre a proposta em **Meus eventos**."         | Aluno                  | vê o erro, envia e localiza a proposta como *Pendente*  | RF-004, RF-015 |
| T4     | "Agora você é gestor de um grupo. **Aprove** uma proposta e **rejeite** outra, explicando o motivo."                                                  | Gestor (Trocar perfil) | 1 aprovada e 1 rejeitada com justificativa              | RF-005         |
| T5     | "Volte a ser aluno. Marque **Tenho interesse** em um evento e ative **só** os lembretes de eventos com interesse."                                    | Aluno                  | interesse marcado; apenas "Lembretes" ligado            | RF-006, RF-008 |

## Registro
| Part.     | Perfil          | Concluiu T1–T5 sem auxílio | Intuitividade (0–10) | Interface (0–10)     | Encontrou erro |
| --------- | --------------- | -------------------------- | -------------------- | -------------------- | -------------- |
| P1        | Discente do CI  | Sim                        | 9                    | 10                   | Não            |
| P2        | Discente do CI  | Sim                        | 8                    | 9                    | Não            |
| P3        | Discente do CI  | Sim                        | 7                    | 9                    | Não            |
| P4        | Discente do CI  | Sim                        | 8                    | 10                   | Não            |
| P5        | Discente do CI  | Sim                        | 9                    | 9,5                  | Não            |
| **Total** | 5 participantes | **5/5 (100%)**             | **média 8,2** (7–9)  | **média 9,5** (9–10) | **0/5**        |

## Sugestões e atritos relatados (paráfrase)
| Part. | Relato                                                                                                                                                       | Tratamento                                                                                                                                                     |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| P1    | Sugere outra paleta de cores e mais imagens para dar mais vida ao site.                                                                                      | Paleta mantida: segue a identidade visual do Aquário UFPB (`RNF-003`). Imagem de capa por evento adiada para depois do MVP (`DEC-009`).                        |
| P2    | Sugere chat por evento e um mecanismo de "pedir para entrar" num grupo, com aceite de um líder e acesso a comunicados privados.                              | Fora do MVP; registrado como candidato a requisito futuro (`DEC-009`).                                                                                         |
| P3    | Gostou do conjunto e vê valor para o Aquário. Clicar num dia sem evento no calendário não dava nenhum retorno.                                               | Corrigido no protótipo: o dia vazio abre o modal "Nenhum evento neste dia" (`INC-015`, `MUD-006`, `RI-021`).                                                   |
| P4    | Gostou no geral. Entende o controle de acesso aos grupos, mas sente falta de poder pedir para entrar num grupo; não há aba para isso no perfil de estudante. | Mesmo tema de P2; fora do MVP (`DEC-009`). O participante entendeu a governança por grupos (`RN-002`).                                                         |
| P5    | Esperava que o sino de notificações mostrasse os eventos novos, e não só os controles de ativar e desativar.                                                 | Central de notificações no próprio sistema adiada (`DEC-009`); no MVP os avisos são por e-mail (`RF-009`, `RF-010`), e o sino abre as preferências (`RF-008`). |

## Limitações
- A conclusão foi registrada por participante (o roteiro inteiro), e não tarefa a tarefa; não houve cronometragem.
- Os 5 participantes têm perfil de discente; nenhum é gestor real de grupo (a T4 foi feita em papel simulado).
- Estes limites descrevem o alcance da validação de interface desta etapa. O projeto entrega especificação e protótipo; backend, autenticação institucional, e-mails e persistência não fazem parte da entrega atual.
