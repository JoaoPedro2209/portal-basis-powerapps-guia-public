# Auditoria de acessibilidade

A demo v1 tinha 18 problemas frente à WCAG 2.1 AA, nenhum crítico. Os 18 estão corrigidos na v2, e a varredura automática agora volta sem violações.

**Padrão:** WCAG 2.1 AA. **Escopo:** as 7 telas, como usuário e como administrador, nos temas claro e escuro.

## Resumo

|  | v1 | v2 |
| --- | --- | --- |
| Problemas encontrados | 18 | 0 em aberto |
| Críticos | 0 | 0 |
| Importantes | 9 | 0 |
| Menores | 9 | 0 |
| Regras violadas na varredura automática | 4 | 0 |

**Como testei.** Varredura com axe-core em 9 estados de tela nos dois temas; percurso só com teclado (Tab, Shift+Tab, Enter, setas); cálculo de contraste dos tokens; medida dos alvos de clique; zoom de 200% e largura de 320 px.

**O que não testei.** Leitor de tela de verdade (Narrador ou NVDA) e o app já montado no Power Apps. A varredura automática pega perto de um terço dos problemas, por isso o percurso manual; a parte de leitor de tela continua pendente.

**O que já passava na v1.** Contraste de todos os textos nos dois temas, zoom de 200% e 320 px sem rolagem horizontal, rótulo em todos os campos, anel de foco visível em todas as paradas e nenhuma informação passada só por cor.

## Achados

### Perceptível

| # | Problema na v1 | Critério | Gravidade | Correção na v2 | No Power Apps |
| --- | --- | --- | --- | --- | --- |
| 1 | Borda de campos e dropdowns com contraste de 1,34:1 | 1.4.11 | Importante | Token novo `clrField` #857C7F, 4,05:1 | `BorderColor = clrField` em TextInput e Dropdown |
| 2 | Texto do espaço reservado da logo com 4,4:1 | 1.4.3 | Menor | Sem transparência: 5,76:1 | Some com a logo oficial. Dê à imagem `AccessibleLabel = "Portal SAP Basis, ir para a Home"` |
| 3 | Tela Time pulava de título nível 1 para nível 3 | 1.3.1 | Menor | Nome das pessoas virou nível 2 | `Role` do Label: `TextRole.Heading1` no título da tela, `Heading2` nos blocos e nomes |
| 4 | Tabelas sem cabeçalho de coluna e de linha marcado | 1.3.1 | Menor | Cabeçalhos marcados | Na galeria, junte a linha no `AccessibleLabel`: "P1 Crítico, resposta em 15 min" |

### Operável

| # | Problema na v1 | Critério | Gravidade | Correção na v2 | No Power Apps |
| --- | --- | --- | --- | --- | --- |
| 5 | Ao abrir a página, o Tab começava depois do item atual do menu; logo e Home só com Shift+Tab | 2.4.3 | Importante | Rolagem do menu refeita sem mexer no ponto de foco | A ordem do Tab segue a posição dos controles. Percorra cada tela com o teclado e não use `TabIndex` maior que 0 |
| 6 | Sem atalho para pular header e menu | 2.4.1 | Importante | Botão "Pular para o conteúdo" como primeira parada | Botão no topo com `OnSelect = SetFocus(lblTitulo)` |
| 7 | Ao trocar de tela, o foco ficava no menu e o título da aba não mudava | 2.4.2, 2.4.3 | Importante | Foco vai para o título da tela; a aba passa a "Chamados · Portal SAP Basis" | Dê nome legível a cada tela ("Chamados", não "scr_Chamados"), porque o leitor anuncia esse nome ao navegar |
| 8 | Depois de salvar, cancelar, desativar ou trocar o plantonista, o foco se perdia | 2.4.3 | Importante | Foco volta para o botão que disparou a ação | `SetFocus(btnAdicionar)` depois do `SubmitForm` ou do `Patch` |
| 9 | Abas de Mudanças sem setas do teclado e sem painel ligado à aba | 2.1.1, 4.1.2 | Importante | Padrão completo de abas: setas, Home, End e painel associado | Use o controle moderno de abas (Tab list), que já traz esse comportamento |
| 10 | Alvos de clique abaixo de 44 px: menu 43, botões 43, campos 36 a 38, abas 35 | 2.5.5 | Menor | Altura mínima de 44 em tudo | `Height` de 44 ou mais em todo controle clicável |
| 11 | Anel de foco com 2,14:1 sobre a faixa escura da demo | 2.4.7 | Menor | Anel claro, 12,87:1 | `FocusedBorderThickness = 2` e `FocusedBorderColor` com contraste em cada fundo |
| 12 | A confirmação sumia em 3 segundos | 2.2.1 | Menor | 6 segundos | `Notify` com o tempo no terceiro argumento |

O item 10 usa o critério 2.5.5, que na WCAG 2.1 é nível AAA; o nível AA só passou a exigir tamanho de alvo na 2.2, com 24 px. Corrigi mesmo assim porque custa pouco.

Os itens 6, 8 e 14 dependem do `SetFocus`, que no Power Apps não alcança controles dentro de galeria, formulário, componente ou contêiner. O [handoff](handoff.md), na seção "Limites do Power Apps que mudam a montagem", diz como contornar cada caso.

### Compreensível

| # | Problema na v1 | Critério | Gravidade | Correção na v2 | No Power Apps |
| --- | --- | --- | --- | --- | --- |
| 13 | Idioma da página não declarado | 3.1.1 | Importante | Declarado como pt-BR | Confirme com o leitor de tela que o app é lido em português |
| 14 | Um erro genérico para o formulário inteiro | 3.3.1 | Importante | Erro por campo, com exemplo, ligado ao campo; o foco vai para o primeiro | Label de erro abaixo de cada campo com `Live = Live.Assertive`, e a borda de erro no campo |
| 15 | Campos obrigatórios sem aviso | 3.3.2 | Importante | Nota "Todos os campos são obrigatórios." e marcação nos campos | `Required = true` nos cartões de dados e a mesma nota |

### Robusto

| # | Problema na v1 | Critério | Gravidade | Correção na v2 | No Power Apps |
| --- | --- | --- | --- | --- | --- |
| 16 | "Editar", "Desativar" e "Chamar no Teams" repetidos 8 vezes sem dizer de quem | 4.1.2 | Menor | Nome acessível "Editar: Fernanda Lopes" | `AccessibleLabel = "Editar: " & ThisItem.Nome` |
| 17 | O resultado da busca mudava sem anúncio | 4.1.3 | Menor | Região viva: "3 pessoas encontradas" | Label com `Live = Live.Polite` e a contagem da galeria |
| 18 | Faixa de controles da demo fora de uma região | Boa prática | Menor | Virou região nomeada | Não se aplica: a faixa não existe no app |

## Contraste de cores (tema claro, v2)

| Elemento | Texto | Fundo | Razão | Mínimo | Passa |
| --- | --- | --- | --- | --- | --- |
| Texto principal no fundo da tela | #333333 | #F5F5F5 | 11,59:1 | 4,5:1 | Sim |
| Texto principal em cartão | #333333 | #FFFFFF | 12,63:1 | 4,5:1 | Sim |
| Texto secundário em cartão | #6A6365 | #FFFFFF | 5,86:1 | 4,5:1 | Sim |
| Texto secundário no fundo da tela | #6A6365 | #F5F5F5 | 5,37:1 | 4,5:1 | Sim |
| Branco no header e no botão primário | #FFFFFF | #CC092F | 5,76:1 | 4,5:1 | Sim |
| Texto de destaque em cartão | #B30828 | #FFFFFF | 7,04:1 | 4,5:1 | Sim |
| Pílula Obrigatório | #B30828 | #FBE8EC | 5,99:1 | 4,5:1 | Sim |
| Pílula "De plantão agora" | #1B7A4B | #E4F3EB | 4,66:1 | 4,5:1 | Sim, com pouca folga |
| Pílula Atenção | #8F5600 | #FBF0DC | 5,32:1 | 4,5:1 | Sim |
| Pílula Aviso | #1F5FA8 | #E5EEF9 | 5,50:1 | 4,5:1 | Sim |
| Pílula neutra | #6A6365 | #EFECEC | 4,99:1 | 4,5:1 | Sim |
| Confirmação (toast) | #F1ECED | #2B2526 | 12,87:1 | 4,5:1 | Sim |
| Borda de campo | #857C7F | #FFFFFF | 4,05:1 | 3:1 | Sim |
| Ícone de check | #1B7A4B | #FFFFFF | 5,34:1 | 3:1 | Sim |

A borda dos cartões (#E2DDDE, 1,34:1) é decorativa e não precisa de 3:1. O tema escuro passou na varredura sem violações; o app no Power Apps terá só o tema claro.

## Navegação por teclado (v2)

| Elemento | Ordem do Tab | Enter ou Espaço | Setas |
| --- | --- | --- | --- |
| Pular para o conteúdo | Primeira parada | Leva o foco ao título da tela |  |
| Logo | Antes do menu | Vai para a Home |  |
| Menu | 7 paradas, na ordem visual | Abre a tela e move o foco para o título |  |
| Cartões de serviço | Uma parada por cartão | Abre a tela |  |
| Abas de Mudanças | Uma parada, na aba selecionada | Seleciona | Esquerda e direita trocam de aba; Home e End vão à primeira e à última |
| Perguntas do FAQ | Uma parada por pergunta | Abre e fecha |  |
| Formulário de pessoa | Campos na ordem visual, depois os botões | Enter envia; com erro, o foco vai ao primeiro campo errado |  |
| Editar e Desativar | Duas paradas por cartão | Executa, e o foco fica no mesmo botão |  |

Não há janelas modais, então não existe armadilha de foco nem uso de Escape.

## Leitor de tela

Previsto pela marcação; não ouvi em um leitor de tela.

| Elemento | Deve ser anunciado como |
| --- | --- |
| Item atual do menu | "Chamados, link, página atual" |
| Critério | Título, depois "Obrigatório" ou "Recomendado" em texto |
| Botões do cartão de pessoa | "Editar: Fernanda Lopes, botão" |
| Campo com erro | Nome do campo, "inválido" e a mensagem |
| Busca | "3 pessoas encontradas" |
| Confirmação | O texto da mensagem, sem tirar o foco de onde está |

## Próximos passos

1. Ao montar cada tela, aplique a coluna "No Power Apps" e rode o verificador de acessibilidade do Studio.
2. Faça três tarefas com Narrador ou NVDA: abrir Chamados pelo menu, trocar de aba em Mudanças e cadastrar uma pessoa errando um campo.
3. Reveja o contraste do header quando a logo oficial entrar.
