# Revisão de textos (UX copy)

A v2 muda 19 textos da v1: um verbo só para as ações no ServiceNow, erro por campo com exemplo, estados vazios que apontam a saída e confirmações que explicam o efeito. Todos já estão aplicados na demo v2.

**Quem lê:** gente de outros times, que quer resolver rápido e não conhece o vocabulário de Basis. **Tom:** direto e próximo, como o time fala.

## Botões e rótulos

| # | Onde | Na v1 | Na v2 | Por quê |
| --- | --- | --- | --- | --- |
| 1 | Cartões de serviço da Home | "Abrir →" nos seis | "Ver critérios", "Ver critérios e janelas", "Ver como pedir", "Ver severidades e plantão", "Ver o time", "Ver respostas" | "Abrir" parecia abrir um chamado. Agora cada cartão diz o que tem do outro lado |
| 2 | Título do cartão de ação | "Tudo certo? Então é com o ServiceNow" | "Conferiu os critérios?" | Mais curto, e lembra a checagem antes de sair do portal |
| 3 | Botão de Mudanças | "Solicitar mudança no ServiceNow" | "Abrir mudança no ServiceNow" | Um verbo só, "Abrir", nas quatro ações, igual ao título das telas |
| 4 | Botão de Alocação | "Solicitar alocação no ServiceNow" | "Abrir pedido de alocação no ServiceNow" | Mesmo verbo; "pedido" deixa claro o que será aberto |
| 5 | Tabela de janelas e nota do botão | "Submeter até", "Submeta dentro do prazo" | "Abrir até", "Abra dentro do prazo" | "Submeter" é jargão e era um terceiro verbo para a mesma ação |
| 6 | Botão do formulário | "Salvar pessoa" | "Adicionar ao time" no cadastro, "Salvar alterações" na edição | O botão diz o resultado de cada caso |
| 7 | Cabeçalhos da tabela de severidades | "Sev.", "Resposta" | "Severidade", "Tempo de resposta" | Sem abreviação; "Resposta" sozinha era ambígua |
| 8 | Etiqueta de aviso | "Info" | "Aviso" | Palavra em português, igual ao nome do bloco |
| 9 | Título da grade da Home | "Como podemos ajudar" | "Como a gente pode ajudar" | Mesma voz do resto do portal |
| 10 | Tela de Alocação | "Critérios para reserva", "reservar alguém", "solicitação de alocação" | "Critérios para alocação", "pedir alguém", "pedido de alocação" | Três nomes para a mesma coisa viraram um |
| 11 | Sete trechos sobre o plantão | "fim de semana" | "final de semana" | Igual ao nome do bloco, "Plantonista do final de semana" |
| 12 | Critério de mudança padrão | "Veja as janelas na tabela ao lado." | "Veja as janelas na tabela “Janelas e prazos”." | No celular a tabela fica embaixo, e leitor de tela não tem "ao lado" |

## Erros do formulário

| # | Onde | Na v1 | Na v2 | Por quê |
| --- | --- | --- | --- | --- |
| 13 | Campo vazio ou e-mail inválido | Um erro só: "Preencha todos os campos, com um e-mail válido, pra salvar." | Um por campo: "Informe o nome completo.", "Informe o cargo. Exemplo: Analista Pleno.", "Informe um e-mail válido. Exemplo: nome@empresa.com.br.", "Informe o horário. Exemplo: 9h às 18h." Mais o resumo "Falta corrigir 2 campos para salvar." | A pessoa vê qual campo corrigir e como |
| 14 | Nome repetido | "Já existe alguém com esse nome no time." | "Já existe alguém com esse nome. Edite o cadastro existente ou use o nome completo." | Diz o que fazer em seguida |
| 15 | Topo do formulário | Sem aviso | "Todos os campos são obrigatórios." | Avisa antes de a pessoa errar |

## Estados vazios

| # | Onde | Na v1 | Na v2 | Por quê |
| --- | --- | --- | --- | --- |
| 16 | Busca do Time sem resultado | "Ninguém encontrado com esse filtro." | "Ninguém encontrado. Tente outro nome ou escolha “Todas” na especialidade." | Aponta a saída |
| 17 | Busca do FAQ sem resultado | "Nenhuma pergunta com esse termo." | "Nenhuma pergunta com esse termo. Tente outra palavra ou chame alguém do time no Teams." | Aponta a saída |

## Confirmações

| # | Onde | Na v1 | Na v2 | Por quê |
| --- | --- | --- | --- | --- |
| 18 | Desativar uma pessoa | "Desativado: Beatriz Nogueira. Os usuários não veem mais essa pessoa." | "Beatriz Nogueira não aparece mais para os usuários. Para voltar, use Reativar." | Diz o efeito e como desfazer |
| 19 | Reativar uma pessoa | "Reativado: Beatriz Nogueira." | "Beatriz Nogueira voltou a aparecer para os usuários." | Diz o efeito, não o nome do comando |

Ficaram como estavam, porque já diziam o que acontece e o que fazer: "Plantonista atualizado: Juliana Castro.", "Chamar no Teams", "De plantão agora", "Próximo plantão" e a trava "Rafael Souza está como plantonista do final de semana. Troque o plantonista antes de desativar."

## Vocabulário fixo

| Use | Evite | Quando |
| --- | --- | --- |
| pedido | solicitação, demanda | Termo geral para qualquer coisa que se pede ao time |
| chamado | ticket | Pedido do dia a dia no ServiceNow (ver a primeira decisão abaixo) |
| Abrir | solicitar, submeter, criar | Toda ação que acontece no ServiceNow |
| alocação | reserva | Pessoa de Basis dedicada a um projeto |
| final de semana | fim de semana | Sempre que falar do plantão |
| desativar, reativar | excluir, remover | A pessoa some da lista, mas o cadastro fica |
| time | equipe | O grupo de Basis |
| a gente, você | nós, o usuário | Texto explicativo |

## Regras de tom

- Texto explicativo (parágrafos, descrições, FAQ) fala como o time: "a gente", "você", frases curtas, "pra" e "pro".
- Botões, rótulos, erros e confirmações usam a voz do sistema: verbo no começo, "para" por extenso, sem gíria.
- Erro diz o que falta e dá um exemplo. Estado vazio diz o que houve e o próximo passo. Confirmação diz o efeito e, quando dá, como desfazer.
- Datas em dd/mm e horas como 17h. O portal é só em português.

## Textos que só existem no app

Estas situações não aparecem na demo; são sugestões para quando você montar no Power Apps.

| Situação | Texto sugerido |
| --- | --- |
| Nenhum plantonista cadastrado | "Plantonista ainda não definido para este final de semana. Fale com a coordenação de Basis." |
| Falha ao gravar | "Não foi possível salvar. Tente de novo." |
| Listas carregando | "Carregando o time…" |
| Alguém sem permissão tenta editar | "Só o time de Basis pode alterar esta informação." |

## Para decidir

1. **Chamado ou RITM.** No áudio original, o nome do pedido saiu transcrito como "hit teams", que parece ser RITM. A demo usa "chamado". Se quem pede fala RITM, o menu e a tela precisam do termo de vocês.
2. **Home, Time e FAQ no menu.** São os três rótulos em inglês ou sigla. Para quem é de fora, "Equipe" ou "Quem somos" pode ser mais claro que "Time". A tarefa 6 do teste de usabilidade mede isso.
3. **"Pra" e "pro".** Se a comunicação interna pedir registro formal, troque por "para" no texto explicativo; botões e erros já estão assim.
