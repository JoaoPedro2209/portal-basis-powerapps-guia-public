# Teste de usabilidade

Sessões individuais de 30 minutos com 3 pessoas de outros times, na demo v2, para saber se quem pede serviço ao Basis acha sozinho o critério certo e o caminho até o ServiceNow. Mais uma sessão curta com alguém do time para as tarefas de administrador.

## O que queremos descobrir

1. A pessoa encontra, sem ajuda, os critérios do que precisa pedir?
2. Ela entende que o pedido é aberto no ServiceNow, e não no portal?
3. Ela acha o plantonista e sabe quando procurá-lo?
4. Os nomes do menu batem com as palavras que ela usa?
5. Alguém do time consegue manter pessoas e plantonista sem instrução?

## Quem chamar

| Perfil | Por quê | Tarefas |
| --- | --- | --- |
| Quem abre chamado com frequência (dev ou funcional SAP) | É o uso mais comum | 1 a 7 |
| Quem responde por mudança em produção | Testa prazos e janelas | 1 a 7 |
| Gerente ou líder de projeto | Testa alocação | 1 a 7 |
| Alguém do time de Basis que não viu o protótipo | Testa o modo administrador | A1 a A3 |

Prefira gente que não participou do desenho do portal. Com 3 pessoas aparecem os problemas grandes, e o mesmo tropeço em 2 das 3 já conta como achado. A prática comum é de 5 a 8 participantes; se der, some mais duas.

## Antes de começar

- [ ] Dar acesso à demo v2 aos participantes. Alternativa: você abre a demo e passa o controle da tela no Teams.
- [ ] Trocar os critérios fictícios pelos reais, se der. Com dados fictícios o teste mede navegação e vocabulário, mas não se o conteúdo responde às dúvidas.
- [ ] Marcar 30 minutos por pessoa e pedir permissão para gravar a tela.
- [ ] Combinar quem modera e quem anota.
- [ ] Duplicar a folha de observação, uma por participante.

## Roteiro da sessão

| Minuto | Etapa | O que fazer |
| --- | --- | --- |
| 0 a 3 | Abertura | Ler o texto de abertura |
| 3 a 6 | Contexto | "Quando foi a última vez que você precisou de algo do time de Basis? Como você fez?" e "Como você sabe hoje o que precisa informar no pedido?" |
| 6 a 24 | Tarefas | Uma por vez, lidas em voz alta. Não ajudar; se a pessoa travar por 1 minuto, dar uma dica e anotar |
| 24 a 28 | Perguntas finais | As quatro perguntas mais abaixo |
| 28 a 30 | Encerramento | Agradecer e perguntar se pode procurar a pessoa de novo |

**Texto de abertura.** "Obrigado por topar. A gente está testando o portal, não você: não existe resposta errada. Os dados que aparecem são de exemplo. Vou te passar algumas situações e peço que você vá falando em voz alta o que está pensando. Durante as tarefas eu não vou ajudar, pra ver como o portal se sai sozinho. Posso gravar a tela?"

## Tarefas

As situações evitam de propósito as palavras do menu, para não entregar o caminho.

| # | Situação lida para a pessoa | Caminho esperado | Conta como sucesso |
| --- | --- | --- | --- |
| 1 | "Olhe esta tela por alguns segundos, sem clicar. Pra que serve este portal? O que você faria primeiro?" | Home | Diz que é para consulta e que os pedidos são feitos no ServiceNow |
| 2 | "Um colega novo precisa de acesso técnico a um sistema SAP. Descubra o que precisa estar no pedido pra ele ser aceito de primeira." | Chamados, critérios de aceite | Cita ao menos dois obrigatórios e aponta o botão do ServiceNow |
| 3 | "Você quer aplicar uma alteração em produção no próximo final de semana. Até quando precisa abrir o pedido e o que precisa estar pronto?" | Mudanças, aba Normal e tabela de janelas | Acha o prazo de PRD e cita rollback ou teste em QAS |
| 4 | "Seu projeto começa em três semanas e vai precisar de alguém de Basis que conheça BTP. Dá tempo? O que você precisa informar?" | Alocação | Acha a antecedência mínima e cita escopo, período ou aprovação |
| 5 | "É sábado à noite e o sistema de produção parou. O que você faz e quem você procura?" | Incidentes, ou o cartão do plantonista na Home | Abre incidente no ServiceNow e diz o nome do plantonista |
| 6 | "Você tem uma dúvida rápida sobre integração entre sistemas. Com quem do Basis você fala, e como?" | Time, filtro por especialidade | Chega a alguém de Integration Suite e ao botão do Teams |
| 7 | "Seu pedido voltou sem ser atendido. Descubra o que fazer." | FAQ | Acha a resposta sobre chamado devolvido |

Tarefas de administrador, com "Ver como administrador" ligado pelo moderador:

| # | Situação lida para a pessoa | Caminho esperado | Conta como sucesso |
| --- | --- | --- | --- |
| A1 | "Entrou uma pessoa nova no time. Coloque ela no portal." | Time, Adicionar pessoa | A pessoa aparece na grade |
| A2 | "O plantonista deste final de semana mudou. Atualize." | Cartão do plantonista | O nome novo aparece no cartão |
| A3 | "Uma pessoa saiu do time. Tire ela do portal." | Time, Desativar | A pessoa some para o usuário. Anotar se quem testa procura por "Excluir" |

## O que anotar em cada tarefa

- Concluiu: sozinha, com dica ou não concluiu.
- Primeiro clique: onde foi e se era o caminho esperado.
- Tempo até a resposta.
- Facilidade: "De 1 a 7, quão fácil foi?" (1 muito difícil, 7 muito fácil).
- As palavras que a pessoa usou para o que procurava e qualquer frase de dúvida.

**Régua para decidir.** Uma tarefa está aprovada quando pelo menos 2 das 3 pessoas concluem sozinhas, com o primeiro clique certo e nota 5 ou mais. Abaixo disso, vira ajuste antes de publicar.

## Perguntas finais

1. "O que você esperava encontrar aqui e não achou?"
2. "Alguma palavra te confundiu?"
3. "Depois de ver o portal, onde você abriria um pedido pro time de Basis?"
4. "Você consultaria isso antes de perguntar no Teams? Por quê?"

## Folha de observação

Participante: · Perfil: · Data:

| Tarefa | Concluiu | Primeiro clique | Tempo | Nota 1 a 7 | O que disse ou fez |
| --- | --- | --- | --- | --- | --- |
| 1 |  |  |  |  |  |
| 2 |  |  |  |  |  |
| 3 |  |  |  |  |  |
| 4 |  |  |  |  |  |
| 5 |  |  |  |  |  |
| 6 |  |  |  |  |  |
| 7 |  |  |  |  |  |

## Hipóteses que o teste confirma ou derruba

| Hipótese | Onde aparece |
| --- | --- |
| "Time" no menu é entendido por quem é de fora | Tarefa 6 |
| As pessoas sabem a diferença entre chamado e mudança | Tarefas 2 e 3 |
| No final de semana, a pessoa abre o incidente antes de chamar o plantonista | Tarefa 5 |
| Fica claro que o portal é só para consulta | Tarefa 1 e pergunta final 3 |
| "Desativar" é entendido como tirar a pessoa do portal | Tarefa A3 |

## Depois das sessões

1. No mesmo dia, junte as folhas e marque o que se repetiu.
2. Classifique cada problema: bloqueia (não concluiu), atrapalha (concluiu com dica ou demora) ou detalhe.
3. Corrija primeiro o que bloqueia e o que apareceu em 2 das 3 pessoas.
4. Com as folhas preenchidas, faça a síntese em temas e ajuste a demo.

## Limites deste teste

- Com 3 pessoas o resultado é qualitativo: mostra onde as pessoas tropeçam, não porcentagens.
- A demo roda no navegador. Login, tempo de carregamento e a tela real do Power Apps ficam de fora; vale repetir as tarefas 2, 3 e 5 quando o app estiver montado.
- Nenhuma sessão cobre leitor de tela. Isso está nos próximos passos da [auditoria de acessibilidade](acessibilidade.md).
