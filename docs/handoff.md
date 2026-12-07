# Handoff: especificação tela a tela

Especificação tela a tela do Portal SAP Basis para montar no Power Apps Canvas. A [auditoria de acessibilidade](acessibilidade.md), a [revisão de textos](ux-copy.md) e o [roteiro do teste de usabilidade](teste-usabilidade.md) ficam em arquivos separados nesta pasta.

## Tokens

Todas as medidas vêm da demo v2 renderizada em 1366 x 768, a mesma tela do Canvas App. Declare os tokens em `App.Formulas` e use o nome, nunca o valor solto, para trocar tudo num lugar só.

| Token | Valor | Onde usa |
| --- | --- | --- |
| `clrPrimary` | #CC092F | Header, botão primário, aba selecionada, barra do item ativo do menu |
| `clrPrimaryInk` | #B30828 | Texto de destaque, links, anel de foco, borda de campo com erro |
| `clrPrimarySoft` | #FBE8EC | Fundo de ícone, avatar e pílula Obrigatório |
| `clrBg` | #F5F5F5 | Fundo das telas |
| `clrSurface` | #FFFFFF | Cartões, menu, campos |
| `clrSunken` | #EFECEC | Pílula neutra, cartão de pessoa inativa |
| `clrText` | #333333 | Texto principal |
| `clrMuted` | #6A6365 | Texto secundário, rótulos, placeholder |
| `clrLine` | #E2DDDE | Borda de cartão e divisores (decorativa) |
| `clrField` | #857C7F | Borda de campo, dropdown, aba e botão secundário |
| `clrOk` / `clrOkSoft` | #1B7A4B / #E4F3EB | Check dos critérios, pílula "De plantão agora" |
| `clrWarn` / `clrWarnSoft` | #8F5600 / #FBF0DC | Pílula Atenção, Inativo, P2 |
| `clrInfo` / `clrInfoSoft` | #1F5FA8 / #E5EEF9 | Pílula Aviso, P3 |
| `clrToast` / `clrToastText` | #2B2526 / #F1ECED | Mensagem de confirmação |

```
clrPrimary = ColorValue("#CC092F");
clrPrimaryInk = ColorValue("#B30828");
clrField = ColorValue("#857C7F");
clrMuted = ColorValue("#6A6365");
```

| Papel do texto | Demo (px / peso) | Size no Power Apps |
| --- | --- | --- |
| Título de tela | 28 / 600 | 21, Semibold |
| Nome do app no header | 19 / 600 | 14, Semibold |
| Título de bloco | 18 / 600 | 13,5, Semibold |
| Título de cartão, nome de pessoa | 16 / 600 | 12, Semibold |
| Corpo | 15 / 400 | 11 |
| Descrição, célula de tabela | 14 / 400 | 10,5 |
| Rótulo de campo, e-mail, nota | 13 / 400 | 10 |
| Pílula, cabeçalho de tabela | 12 / 600 | 9, Semibold |

Fonte Segoe UI em tudo, altura de linha 1,5. O Size do Power Apps é em pontos, então usei px x 0,75; confira o primeiro título no Studio antes de replicar.

| Medida | Valor |
| --- | --- |
| Coluna de conteúdo | X = 109, largura 1148 |
| Espaço entre blocos | 24 |
| Espaço entre cartões de uma grade | 16 |
| Padding de painel | 20 |
| Padding de cartão (serviço, pessoa) | 18 |
| Altura mínima de qualquer controle clicável | 44 |
| Raio | 6 em cartões, 4 em botões e campos, total em pílulas e avatares |
| Sombra de cartão | 0 1 2 e 0 2 8, preto a 6 a 8% |

## Casca do app

Header e menu ficam fixos no topo de todas as telas e ocupam 102 px; o conteúdo começa em Y = 102. Monte como um componente (`cmpCasca`) com uma propriedade de entrada `TelaAtual`.

| Elemento | X | Y | L x A | Especificação |
| --- | --- | --- | --- | --- |
| Header | 0 | 0 | 1366 x 56 | Fill `clrPrimary` |
| Logo | 109 | 15 | 51 x 27 na demo | Troque pela logo oficial, até 32 de altura. Clicar leva à Home |
| Nome do app | 172 | 14 | 151 x 29 | "Portal SAP Basis", 19 px / 600, branco |
| Avatar do usuário | 1123 | 13 | 30 x 30 | Círculo, foto de `Office365Users.MyProfileV2()` |
| Nome do usuário | 1163 | 13 | até 1257 | 14 px, branco, uma linha |
| Menu | 0 | 56 | 1366 x 46 | Fill `clrSurface`, borda inferior 1 px `clrLine` |
| Item do menu | a partir de 109 | 56 | largura do texto + 28, altura 45 | 14 px / 600, `clrMuted` |
| Corpo | 109 | 102 | 1148 x 666 | Contêiner vertical com rolagem, padding superior 28, inferior 56 |
| Rodapé | 0 | fim do conteúdo | 1366 x 53 | Borda superior 1 px, 13 px `clrMuted`; crédito à esquerda, versão à direita |

Itens do menu, nesta ordem: Home, Time, Chamados, Mudanças, Alocação, Incidentes, FAQ.

| Estado do item do menu | Aparência |
| --- | --- |
| Normal | Texto `clrMuted`, sem barra |
| Hover | Texto `clrText` |
| Tela atual | Texto `clrPrimaryInk` e barra inferior de 3 px em `clrPrimary` |
| Foco pelo teclado | Anel de 2 px em `clrPrimaryInk`, afastado 2 px |

Várias telas passam de 666 px de altura (a Home tem 1027), por isso o corpo precisa rolar: use um contêiner com `LayoutOverflowY = LayoutOverflow.Scroll` em vez de posicionar controles soltos na tela.

## Home (scr_Home)

A Home tem quatro blocos empilhados: avisos, uma linha com "Quem somos" e o plantonista, e a grade de serviços. Y abaixo é medido a partir do topo do header.

| Bloco | X | Y | L x A | Conteúdo e medidas |
| --- | --- | --- | --- | --- |
| Avisos | 109 | 130 | 1148 x 45 por aviso | Galeria vertical, 8 entre itens. Padding 10 / 14. Pílula de tipo (22 de altura, 12 px / 600) e mensagem em 15 px |
| Quem somos | 109 | 252 | 708 x 367 | Painel com padding 20. Título 28 / 600, texto 15 px, segundo parágrafo em `clrMuted`, botão primário "Conheça o time" 145 x 44 |
| Faixa do time (dentro do painel) | 130 | 513 | 666 x 85 | Divisor 1 px, 6 avatares de 40 sobrepostos em 8, "N pessoas em 6 especialidades", horário de atendimento em 13 px |
| Plantonista | 841 | 252 | 416 x 316 | Mesmo componente da tela Incidentes; detalhe abaixo |
| Título "Como a gente pode ajudar" | 109 | 643 | 18 px / 600 |  |
| Grade de serviços | 109 | 676 | 3 colunas de 372 x 190 | 6 cartões, 16 entre eles |

**Cartão de serviço.** Padding 18, itens separados por 10: caixa de ícone 40 x 40 (raio 6, fundo `clrPrimarySoft`, ícone `clrPrimaryInk`), título 16 / 600, descrição 14 px `clrMuted` em até duas linhas, e a chamada em 14 / 600 `clrPrimaryInk` colada na base. O cartão inteiro é clicável: `OnSelect = Navigate(TelaDestino)`. No hover a borda passa de `clrLine` para `clrPrimary`.

**Cartão do plantonista (****`cmpPlantao`****).** Padding 20, itens separados por 14.

| Linha | Medidas | Regra |
| --- | --- | --- |
| Título e status | 18 / 600 + pílula de 22 | Pílula "De plantão agora" (ok) se `Now()` está entre Inicio e Fim; senão "Próximo plantão" (neutra) |
| Pessoa | Avatar 48, nome 16 / 600, cargo e especialidade em 13 px | Vem de `First(SortByColumns(Filter(Plantao, Fim >= Now()), "Inicio")).Plantonista` |
| Período | 15 px / 700 | Formato "Sexta 13/11, 17h até segunda 16/11, 7h" |
| Nota e e-mail | 13 px `clrMuted` | E-mail selecionável, quebra linha se for longo |
| Botão Teams | 374 x 44, secundário | Abre o chat com a pessoa |
| Área do administrador | Divisor tracejado, dropdown 374 x 44, botão primário 374 x 44, nota de 13 px | `Visible = varIsAdmin`. Com ela o cartão vai a 496 de altura |

Se não houver aviso ativo, o bloco de avisos some (`Visible = !IsEmpty(galAvisos.AllItems)`) e os demais sobem.

## Time (scr_Time)

A tela lista as pessoas ativas em uma grade de quatro colunas, com busca e filtro; no modo administrador ganha cadastro, edição e desativação.

| Elemento | X | Y | L x A | Especificação |
| --- | --- | --- | --- | --- |
| Título e subtítulo | 109 | 130 | até 643 de largura | 28 / 600 e 16 px `clrMuted`, 8 entre eles |
| Busca por nome | 109 | 267 | 320 x 44 | Rótulo de 13 px acima (4 de distância), placeholder "Ex.: Fernanda" |
| Dropdown de especialidade | 441 | 267 | 320 x 44 | Primeira opção "Todas" |
| Botão "Adicionar pessoa" | 109 | 335 | 158 x 44 | Primário. `Visible = varIsAdmin` |
| Grade | 109 | 403 (335 sem o botão) | 4 colunas de 275 | 16 entre cartões |

**Cartão de pessoa.** 275 de largura, padding 18, itens separados por 12.

| Linha | Medidas |
| --- | --- |
| Avatar e nome | Avatar 48 (iniciais em 16 / 600 se não houver foto), nome 16 / 600, cargo 13 px `clrMuted` |
| Especialidade | Pílula neutra de 22 de altura |
| E-mail e horário | 13 px `clrMuted`; e-mail quebra linha |
| "Chamar no Teams" | 237 x 44, secundário, colado na base |
| Editar e Desativar | Dois botões de 115 x 44, 13 px / 600, acima de um divisor tracejado. `Visible = varIsAdmin` |

| Estado do cartão | Aparência |
| --- | --- |
| Ativo | Fundo `clrSurface`, borda 1 px `clrLine`, sombra |
| Inativo (só o administrador vê) | Fundo `clrSunken`, borda tracejada, sem sombra, pílula "Inativo" ao lado da especialidade, botão vira "Reativar" |

**Formulário (****`frmMembro`****).** Abre no lugar do botão "Adicionar pessoa" e empurra a grade para baixo: painel de 1148 de largura, padding 20. Título 18 / 600 ("Adicionar pessoa ao time" ou "Editar" + nome), nota "Todos os campos são obrigatórios.", cinco campos de 212 x 44 numa linha com 12 entre eles, e os botões na base.

| Campo | Tipo | Validação e mensagem |
| --- | --- | --- |
| Nome | Texto | Vazio: "Informe o nome completo." Repetido: "Já existe alguém com esse nome. Edite o cadastro existente ou use o nome completo." |
| Cargo | Texto | Vazio: "Informe o cargo. Exemplo: Analista Pleno." |
| Especialidade | Dropdown | BTP, S/4HANA, Integration Suite, Identity, HANA DB, ECC |
| E-mail | Texto | Inválido: "Informe um e-mail válido. Exemplo: nome@empresa.com.br." |
| Horário | Texto | Vazio: "Informe o horário. Exemplo: 9h às 18h." |
| Foto | Imagem | Não está na demo; inclua no app |

Botão principal: "Adicionar ao time" no cadastro e "Salvar alterações" na edição; ao lado, "Cancelar" (secundário).

| Ação | Fórmula |
| --- | --- |
| Galeria | `Filter(Membros, Ativo \|\| varIsAdmin, StartsWith(Nome, txtBusca.Text), IsBlank(ddEsp.Selected.Value) \|\| Especialidade.Value = ddEsp.Selected.Value)` |
| Adicionar | `NewForm(frmMembro)` |
| Editar | `EditForm(frmMembro)` com `Item = galMembros.Selected` |
| Salvar | `SubmitForm(frmMembro)`; no `OnSuccess`, fecha o formulário e mostra a confirmação |
| Desativar / Reativar | `Patch(Membros, ThisItem, {Ativo: !ThisItem.Ativo})` |
| Trava do plantonista | Se a pessoa é a plantonista do registro vigente, não desativa e mostra a mensagem pedindo a troca |

## Telas de critérios (scr_Chamados, scr_Mudancas, scr_Alocacao)

As três telas usam o mesmo modelo de duas colunas: critérios à esquerda, ação e apoio à direita. Monte uma e duplique.

| Elemento | X | Y | L x A | Especificação |
| --- | --- | --- | --- | --- |
| Título e subtítulo | 109 | 130 | até 643 | 28 / 600 e 16 px `clrMuted` |
| Coluna de critérios | 109 | 244 | 708, altura do conteúdo | Painel com padding 20, título 18 / 600 |
| Coluna lateral | 841 | 244 | 416 | Blocos empilhados com 16 entre eles |
| Cartão de ação | 841 | 244 | 416 x 171 | Padding 20: título "Conferiu os critérios?" 18 / 600, nota 13 px, botão primário 374 x 44 com ícone de link externo |
| Painéis de apoio | 841 | abaixo do cartão | 416 | Título 18 / 600 e lista de 14 px com marcador de 5 px |

**Item de critério.** Largura 666, cerca de 62 de altura com uma linha de descrição, divisor de 1 px entre itens e 14 de respiro acima e abaixo.

| Parte | Medidas |
| --- | --- |
| Ícone de check | 22 x 22, `clrOk`, à esquerda |
| Título | 15 px / 700, a 12 do ícone |
| Pílula | Alinhada à direita, 22 de altura: "Obrigatório" (`clrPrimaryInk` sobre `clrPrimarySoft`) ou "Recomendado" (neutra) |
| Descrição | 14 px `clrMuted`, quebra em quantas linhas precisar |

| Tela | Coluna de critérios | Coluna lateral |
| --- | --- | --- |
| Chamados | `Filter(Criterios, Categoria = "Chamado")` | Botão "Abrir chamado no ServiceNow"; listas "O que o chamado precisa ter" e "O que a gente atende por chamado" |
| Mudanças | Abas Padrão, Normal e Emergencial; a galeria filtra pelo tipo escolhido | Botão "Abrir mudança no ServiceNow"; tabela "Janelas e prazos" |
| Alocação | `Filter(Criterios, Categoria = "Alocacao")` | Botão "Abrir pedido de alocação no ServiceNow"; "Passo a passo" com 5 etapas numeradas |

**Abas de Mudanças.** Três pílulas de 44 de altura, padding horizontal 16, 6 entre elas, texto 14 / 600. Normal: fundo `clrSurface`, borda 1 px `clrField`, texto `clrMuted`. Selecionada: fundo e borda `clrPrimary`, texto branco. Abre em "Normal". Abaixo das abas vem uma frase de resumo do tipo em `clrMuted` e depois os critérios.

**Tabela Janelas e prazos.** Três colunas (Ambiente, Janela, Abrir até). Cabeçalho 12 px / 600 em maiúsculas `clrMuted`; células 14 px com padding 10 / 12 e linha de 1 px entre elas; a coluna Ambiente em 600.

**Passo a passo de Alocação.** Cinco itens com 14 entre eles; número num círculo de 26 (`clrPrimarySoft`, texto `clrPrimaryInk` 13 / 600) e o texto em 15 px a 12 do círculo.

Botões de ação: `Launch(LookUp(Links, Categoria = "Chamado").URL)`, trocando a categoria em cada tela. O link abre o ServiceNow em outra aba.

## Incidentes e FAQ

**scr_Incidentes** abre com a tabela de severidades em largura total e, abaixo, repete o modelo de duas colunas com o checklist à esquerda e a ação mais o plantonista à direita.

| Elemento | X | Y | L x A | Especificação |
| --- | --- | --- | --- | --- |
| Painel de severidades | 109 | 244 | 1148 x 291 | Padding 20, título "Severidades e tempo de resposta" 18 / 600 |
| Tabela | 130 | 300 | 1106 x 213 | Cabeçalho de 39, quatro linhas de 43 |
| Checklist "Antes de acionar" | 109 | 558 | 708 | Mesmo item de critério, sem pílula; 4 itens |
| Cartão de ação | 841 | 558 | 416 x 151 | Botão "Abrir incidente no ServiceNow" |
| Plantonista | 841 | 725 | 416 x 316 | Componente `cmpPlantao`, igual ao da Home |

| Coluna da tabela | Conteúdo | Estilo |
| --- | --- | --- |
| Severidade | Pílula "P1 · Crítico", "P2 · Alto", "P3 · Médio", "P4 · Baixo" | P1 em `clrPrimaryInk` sobre `clrPrimarySoft`, P2 na cor de atenção, P3 na cor de aviso, P4 neutra |
| Quando usar | Uma frase | 14 px, quebra linha |
| Tempo de resposta | "15 min", "1 h", "4 h úteis", "2 dias úteis" | 14 px / 700, sem quebra |
| Cobertura | Horário comercial, com ou sem plantão | 14 px |

A severidade nunca depende só da cor: a pílula sempre traz o código e o nome.

**scr_FAQ** tem a busca e uma lista de perguntas que abrem e fecham.

| Elemento | X | Y | L x A | Especificação |
| --- | --- | --- | --- | --- |
| Busca | 109 | 243 | 320 x 44 | Rótulo "Buscar", placeholder "Ex.: transporte"; procura na pergunta e na resposta |
| Item fechado | 109 | 311 | 820 x 53 | Pergunta 15 / 600, padding 14 / 16, 8 entre itens |
| Item aberto | 109 |  | 820, altura do texto | Resposta 15 px `clrMuted`, padding 0 / 16 / 16, até 68 caracteres por linha |

Na demo dá para abrir várias perguntas ao mesmo tempo. No Power Apps, uma galeria de altura flexível com `varFaqAberta` (abre uma por vez) é mais simples e funciona igual para quem usa.

## Estados e casos de borda

Todo controle clicável tem os estados abaixo; a demo v2 mostra todos, menos os marcados como "só no app".

| Elemento | Estado | Comportamento |
| --- | --- | --- |
| Botão primário | Normal | Fundo `clrPrimary`, texto branco 15 / 600, raio 4, altura 44 |
| Botão primário | Hover | Fundo 8% mais claro |
| Botão primário | Desabilitado (só no app) | `DisplayMode.Disabled` enquanto o `SubmitForm` ou o `Patch` não termina, para não gravar duas vezes |
| Botão secundário | Normal | Transparente, borda 1 px `clrField`, texto `clrPrimaryInk` |
| Botão secundário | Hover | Fundo `clrPrimarySoft` |
| Qualquer controle | Foco pelo teclado | Anel de 2 px `clrPrimaryInk` afastado 2 px; branco quando o controle está sobre o header |
| Campo de texto e dropdown | Normal | Fundo `clrSurface`, borda 1 px `clrField`, altura 44 |
| Campo de texto | Erro | Borda 2 px `clrPrimaryInk` e mensagem de 13 px / 600 logo abaixo; o foco vai para o primeiro campo com erro |
| Formulário | Erro | Resumo acima dos botões: "Falta corrigir N campos para salvar." |
| Confirmação (toast) | Depois de salvar, desativar ou trocar o plantonista | Faixa escura centralizada na base, 14 px, some em 6 segundos. No app, `Notify(texto, NotificationType.Success)` |
| Troca de tela |  | `Navigate(tela, ScreenTransition.Fade)`; sem outras animações |

| Caso de borda | O que mostrar |
| --- | --- |
| Busca do Time sem resultado | "Ninguém encontrado. Tente outro nome ou escolha “Todas” na especialidade." em uma caixa tracejada na largura da grade |
| Busca do FAQ sem resultado | "Nenhuma pergunta com esse termo. Tente outra palavra ou chame alguém do time no Teams." |
| Nenhum aviso ativo | O bloco some |
| Nenhum plantonista cadastrado para o fim de semana (só no app) | A demo não trata. Sugestão: "Plantonista ainda não definido para este final de semana." e o contato da coordenação |
| Nome ou cargo muito longo | Uma linha, cortado com reticências e o texto inteiro no `Tooltip` |
| E-mail longo | Quebra em duas linhas, nunca corta |
| Descrição longa num cartão de serviço | Até 3 linhas; a grade mantém os cartões da mesma altura |
| Time com mais de 12 pessoas | A grade continua em 4 colunas e a tela rola |
| Listas carregando (só no app) | Indicador de carregamento no lugar da galeria até os dados chegarem |
| Falha ao gravar (só no app) | Mantém o formulário aberto com os dados e mostra `Notify("Não foi possível salvar. Tente de novo.", NotificationType.Error)` |
| Tela menor que 1366 | O Canvas escala a tela inteira (Scale to fit). Layout para celular é um trabalho à parte; a demo já mostra como os blocos empilham em uma coluna |

Acessibilidade no app (foco, rótulos, ordem do Tab, anúncios) está detalhada na [auditoria de acessibilidade](acessibilidade.md), com a propriedade do Power Apps para cada item.

## Limites do Power Apps que mudam a montagem

A demo é HTML, e oito coisas que ela faz não existem iguais no Canvas. A coluna da direita é o que montar no lugar, segundo a documentação da Microsoft.

| Ponto | O que a Microsoft documenta | O que fazer aqui |
| --- | --- | --- |
| Nome das telas | O leitor de tela anuncia o nome da tela quando ela carrega | No Studio, dê às telas os nomes "Home", "Time", "Chamados", "Mudanças", "Alocação", "Incidentes" e "FAQ". Os nomes `scr_...` deste documento servem só de referência |
| Ordem de leitura e do Tab | Segue a posição X e Y dos controles, não a árvore; controles de um mesmo contêiner são lidos juntos | Um contêiner por cartão ou painel. Nunca `TabIndex` maior que 0 |
| Abas de Mudanças | Galeria não serve para abas; a lista de abas precisa responder às setas | Controle Tab list |
| Tabelas de janelas e de severidades | Galeria em linhas e colunas não é lida como tabela | Controle Data table, ou galeria de uma coluna com um item por linha e a linha inteira no `AccessibleLabel` |
| Perguntas do FAQ | Não há controle pronto de abrir e fechar | Botão com `AccessibleLabel = ThisItem.Pergunta & If(aberta, ". Expandido", ". Recolhido")` e a resposta logo abaixo dele |
| `SetFocus` | Só vale para Button, Icon, Image, Label e TextInput, e não alcança controles dentro de galeria, formulário, componente ou contêiner | Ver os três casos abaixo |
| Janelas sobrepostas | Diálogo por cima do conteúdo não é suportado | O formulário de pessoa abre na própria tela, como na demo, ou em tela separada. Confirmações com `Notify` |
| Regiões (menu, cabeçalho) | Só a região principal existe | Todo título de bloco é um Label com `Role` de título, para quem navega por títulos |

**O que o limite do ****`SetFocus`**** muda.** Este documento pede o corpo da tela dentro de um contêiner com rolagem, e o `SetFocus` não alcança controles dentro de contêiner. São três consequências:

- "Pular para o conteúdo": o botão e o título da tela precisam ficar fora de contêiner. Se a casca for componente, exponha um evento e chame `SetFocus(lblTitulo)` na tela.
- Erro no formulário: dentro de um Edit form não dá para levar o foco ao primeiro campo errado. Use as mensagens de erro dos cartões com um `Notify` de erro, ou monte os cinco campos como TextInput soltos com `Patch`, que aceitam `SetFocus`.
- Editar e Desativar ficam dentro da galeria, então o foco não volta para o botão depois da ação. Confirme com `Notify`.

Não chame `SetFocus` no `OnVisible` da tela: isso impede a leitura do nome dela.

Nada disso foi testado no Studio. Monte primeiro a tela Time, que reúne os três casos, e valide com o teclado antes de replicar.

Fontes: [Criar apps de tela acessíveis](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessible-apps), [Organizar controles em apps acessíveis](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessible-apps-structure), [Limitações de acessibilidade](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessible-apps-limitations), [Função SetFocus](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-setfocus) e [Controle Label](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-text-box), consultadas em 12/11/2026.
