# Portal SAP Basis — Guia de implantação no Power Apps

Passo a passo para montar o portal do time de SAP Basis como app de tela (Canvas) no Power Apps, usando listas do SharePoint como fonte de dados.

| Arquivo | O que é |
| --- | --- |
| `README.md` | Este guia |
| `Portal-Basis-listas.xlsx` | Planilha com uma tabela por aba, para criar oito das nove listas no SharePoint (Novo > Lista > Do Excel) |
| `demo/portal-basis-demo.html` | Protótipo navegável do portal, com dados fictícios. Serve de molde visual para montar as telas |
| `docs/handoff.md` | Especificação tela a tela: tokens de cor e fonte, medidas, estados e fórmulas para montar no Power Apps |
| `docs/acessibilidade.md` | Auditoria WCAG 2.1 AA da demo, com o equivalente de cada correção no Power Apps |
| `docs/ux-copy.md` | Revisão dos textos de botões, erros e confirmações, com vocabulário fixo e regras de tom |
| `docs/teste-usabilidade.md` | Roteiro de teste com 3 pessoas de outros times, tarefas e folha de observação |

Para ver a demo, baixe o arquivo e abra no navegador. Na faixa escura do topo, "Ver como administrador" mostra os botões de edição e "Ver mapeamento Power Apps" mostra qual controle e fórmula corresponde a cada bloco.

O link para o documento de estrutura aponta para uma página privada no Claude e só abre para quem tiver acesso a ela.

## Visão geral

A demo é uma página HTML e o Power Apps Canvas não importa HTML: o portal é recriado no Power Apps Studio, tela por tela, com as listas do SharePoint como fonte de dados. A demo e o [handoff](docs/handoff.md) servem de molde, com medidas, cores, textos e fórmulas.

O caminho, nesta ordem:

1. Confirmar ambiente, licença e regras com o time de Power Platform do banco.
2. Criar o site e as listas no SharePoint, importando a planilha `Portal-Basis-listas.xlsx`.
3. Criar o app em branco e conectar as listas.
4. Montar as telas, começando pela tela do time.
5. Publicar, compartilhar e testar com alguém de fora do time.

As fórmulas deste guia estão no formato em inglês, com vírgula separando argumentos. Se o seu Studio estiver em português, ele usa `;` no lugar de `,` e `;;` no lugar de `;` (veja "Problemas comuns").

## Antes de começar

Num banco, quem define onde o app pode morar é o time que administra o Power Platform. Confirme estes pontos com eles antes de criar qualquer coisa, porque mudar de ambiente depois dá retrabalho.

- [ ] **Ambiente:** em qual ambiente o app deve ser criado. Evite o ambiente padrão (Default) se houver um ambiente de desenvolvimento ou de time.
- [ ] **Seu acesso:** você precisa do papel Environment Maker (criador de ambiente) nesse ambiente para criar apps.
- [ ] **Conectores liberados:** a política de DLP do ambiente precisa permitir o conector SharePoint.
- [ ] **Licença:** usando só o SharePoint, o app fica com conectores padrão, que não exigem licença especial. Confirme que não há regra interna diferente.
- [ ] **Solução:** se o banco exige que todo app nasça dentro de uma solução (para passar de desenvolvimento para produção), crie a solução primeiro e o app dentro dela.
- [ ] **Site do SharePoint:** se você pode criar um site novo ou se precisa pedir um. O guia assume um site chamado Portal Basis.
- [ ] **Grupos:** um grupo de segurança com o time de Basis (quem edita) e um com o público do portal (quem só lê). Para mais de 100 pessoas, a Microsoft recomenda compartilhar com grupo de segurança, não pessoa a pessoa.

## Parte 1 — Criar as listas no SharePoint

São nove listas. Oito saem prontas da planilha `Portal-Basis-listas.xlsx`, que tem uma tabela por aba; a lista Plantao é criada à mão porque usa uma coluna de pesquisa, que a importação não cria.

1. **Edite a planilha antes de importar.** Troque as pessoas de exemplo da aba Membros pelo time real, com o e-mail corporativo de cada um, e as URLs `SUBSTITUIR` da aba Links pelos links do catálogo do ServiceNow. O restante é o conteúdo da demo: dá para importar assim e revisar depois, direto na lista. Não renomeie os cabeçalhos, porque eles viram o nome interno das colunas usado nas fórmulas.
2. **Crie o site.** No SharePoint, crie um site de equipe chamado Portal Basis (ou use o que o time de Power Platform indicar).
3. **Ajuste as permissões do site.** Em Configurações > Permissões do site, coloque o grupo do time de Basis em Membros (editar) e o grupo do público do portal em Visitantes (ler). O app usa a conta de quem está abrindo: quem não tiver leitura no site vê as telas vazias, e quem não tiver edição não consegue salvar, mesmo que o botão apareça.
4. **Importe cada lista.** No site, clique em Novo > Lista > Do Excel, envie a planilha e escolha a tabela (Membros, Servicos, Criterios, Links, Avisos, FAQ, Janelas, Severidades). Na tela de personalização, ajuste o tipo de cada coluna pela tabela abaixo e dê à lista o mesmo nome da tabela. Repita oito vezes.
5. **Confira os tipos depois.** Se algum tipo não aparecer na importação, troque em Configurações da lista > coluna. Nas colunas de Escolha, confira se todas as opções da tabela abaixo estão cadastradas.
6. **Crie a coluna Foto.** Na lista Membros, adicione uma coluna do tipo Imagem chamada Foto. Ela não vem da planilha.
7. **Crie a lista Plantao à mão.** Novo > Lista > Lista em branco, com o nome Plantao. Adicione as colunas Plantonista (Pesquisa, apontando para a lista Membros, mostrando a coluna Nome), Inicio e Fim (Data e hora, com hora incluída) e Observacao (texto). Não precisa cadastrar nada: o primeiro plantão é salvo pelo próprio app.

| Lista | Colunas e tipos | Para que serve |
| --- | --- | --- |
| Membros | Nome, Cargo, Email, Horario: texto · Especialidade: escolha (BTP, S/4HANA, Integration Suite, Identity, HANA DB, ECC) · Ordem: número · Ativo: sim/não · Foto: imagem | Tela do time, plantonista e quem é administrador |
| Servicos | Titulo, Chamada: texto · Descricao: várias linhas · TelaDestino: escolha (Chamados, Mudancas, Alocacao, Incidentes, Time, FAQ) · Ordem: número · Ativo: sim/não | Cartões da Home |
| Criterios | Titulo: texto · Descricao: várias linhas · Categoria: escolha (Chamado, Mudanca, Alocacao, Incidente) · TipoMudanca: escolha (Padrão, Normal, Emergencial) · Obrigatorio, Ativo: sim/não · Ordem: número | Critérios de todas as telas e o "Antes de acionar" |
| Links | Categoria: escolha (Chamado, Mudanca, Alocacao, Incidente) · Rotulo, URL: texto | Botões que abrem o ServiceNow |
| Avisos | Titulo: texto · Mensagem: várias linhas · Tipo: escolha (Aviso, Atenção, Crítico) · DataInicio, DataFim: data | Faixa de avisos da Home |
| FAQ | Pergunta: texto · Resposta: várias linhas · Ordem: número | Tela FAQ |
| Janelas | Ambiente, Janela, Prazo: texto · Ordem: número | Tabela de janelas em Mudanças |
| Severidades | Codigo, Nome, TempoResposta, Cobertura: texto · QuandoUsar: várias linhas · Ordem: número | Tabela de Incidentes |
| Plantao | Plantonista: pesquisa em Membros (Nome) · Inicio, Fim: data e hora · Observacao: texto | Cartão do plantonista |

Em relação ao [documento de estrutura](https://claude.ai/artifact/UHbNqEcULRhLjcQaEGTSAA), entram duas listas novas (Janelas e Severidades), a coluna TipoMudanca em Criterios e a coluna Chamada em Servicos, para que o time edite esses textos sem republicar o app. A coluna Ícone saiu: o ícone de cada cartão fica fixo no app.

## Parte 2 — Conectar o SharePoint ao app

A conexão é feita uma vez, dentro do app, e serve para as nove listas.

1. **Crie o app em branco.** Em [make.powerapps.com](https://make.powerapps.com), confira no canto superior direito se está no ambiente combinado. Clique em Criar > App em branco > App de tela em branco, nome "Portal SAP Basis", formato Tablet. O Studio abre com uma tela vazia.
2. **Abra o painel de dados.** Na barra da esquerda do Studio, clique em Dados (o ícone de cilindro) e depois em Adicionar dados.
3. **Escolha o conector.** Digite SharePoint na busca e clique no conector SharePoint. Se for a primeira vez, ele pede para criar a conexão: escolha Conectar diretamente (serviços de nuvem) e entre com a sua conta corporativa. A opção com gateway é só para SharePoint instalado em servidor local, não é o caso.
4. **Aponte para o site.** Em Conectar a um site do SharePoint, escolha o Portal Basis em Sites recentes ou cole a URL do site (algo como `https://<empresa>.sharepoint.com/sites/PortalBasis`) e clique em Conectar.
5. **Marque as listas.** Em Escolher uma lista, marque as nove e clique em Conectar. Se alguma não aparecer, digite o nome dela em Inserir nome de tabela personalizada. As nove passam a aparecer no painel de Dados.
6. **Teste com uma fórmula.** Insira uma galeria vertical na tela e, na propriedade `Items`, escreva `Filter(Membros, Ativo)`. Se as pessoas aparecerem, a conexão está certa. Pode apagar essa galeria depois.
7. **Defina quem é administrador.** Selecione App na árvore de controles e, em `OnStart`, cole a fórmula abaixo. Ela considera administrador quem está ativo na lista Membros, ou seja, o próprio time de Basis. Depois clique nos três pontos ao lado de App > Executar OnStart para carregar no Studio.

```
Set(varIsAdmin, !IsBlank(LookUp(Membros, Email = User().Email && Ativo)));
Set(varPlantao, First(SortByColumns(Filter(Plantao, Fim >= Now()), "Inicio", SortOrder.Ascending)))
```

A variável `varIsAdmin` só mostra ou esconde os botões de edição. Quem realmente bloqueia a escrita é a permissão do site no SharePoint (Parte 1, passo 3). O e-mail na lista Membros precisa ser igual ao da conta do Microsoft 365 da pessoa.

**Como cada tipo de coluna aparece nas fórmulas**

| Tipo no SharePoint | Como usar na fórmula | Exemplo |
| --- | --- | --- |
| Texto, número, sim/não, data | Direto pelo nome | `ThisItem.Nome`, `ThisItem.Ativo` |
| Escolha | Pelo `.Value` | `ThisItem.Especialidade.Value` |
| Pesquisa (Plantonista) | `.Value` mostra o nome, `.Id` aponta o item em Membros | `LookUp(Membros, ID = varPlantao.Plantonista.Id)` |
| Imagem (Foto) | Direto na propriedade `Image` do controle de imagem | `ThisItem.Foto` |

**Delegação.** O SharePoint só filtra do lado dele algumas operações; o resto o app faz sozinho, olhando no máximo as primeiras 500 linhas (limite padrão, que pode ser aumentado nas configurações do app). Com as listas do portal isso não é problema, porque todas têm poucas dezenas de itens. Quando o Studio mostrar um triângulo amarelo de delegação numa fórmula, é esse aviso.

**Mudou uma coluna no SharePoint?** No painel de Dados, clique nos três pontos da lista > Atualizar. Renomear uma coluna no SharePoint não muda o nome interno dela: o app continua enxergando o nome antigo. Se precisar trocar o nome, crie uma coluna nova.

## Parte 3 — Levar o portal para o Power Apps

Não existe importação da demo: ela é HTML com JavaScript, e o app de tela é montado com controles do próprio Power Apps. Existem quatro caminhos, e só um serve bem para este portal.

| Caminho | Como funciona | Licença de quem usa | Serve aqui? |
| --- | --- | --- | --- |
| **Recriar como app de tela** | Montar as telas no Studio seguindo a demo e o handoff | Sem licença extra, só com SharePoint | **Sim, é o recomendado** |
| Code app | Reescrever a demo como projeto React ou Vite e publicar com a CLI do Power Platform. Ficou disponível para uso geral em fevereiro de 2026 | Power Apps Premium para cada pessoa que abrir | Só se o banco já licencia Premium para todos e o administrador habilitar code apps no ambiente |
| Gerar app a partir da lista | Na lista do SharePoint, Integrar > Power Apps > Criar um app | Sem licença extra | Não para o portal. Gera três telas simples de cadastro; pode servir para o time testar a lista Membros |
| Colar o HTML num controle de texto HTML | O controle mostra HTML, mas não executa JavaScript | Sem licença extra | Não. Menu, busca, abas e cadastro param de funcionar |

**O que acelera a recriação**

- **Tokens de cor e fonte prontos.** O handoff traz a lista de cores para colar em `App.Formulas`. Use sempre o nome (`clrPrimary`), nunca o código da cor, e qualquer ajuste fica num lugar só.
- **Copiar e colar controles.** Monte um controle uma vez (o item de critério, o cartão de pessoa, o cartão de ação), clique com o botão direito > Copiar e cole em outra tela. O Studio também mostra o código de um controle (botão direito > Exibir código), que você pode guardar e colar de volta depois.
- **Componente para o topo.** Header e menu viram um componente usado nas sete telas. Mudou o menu, muda em todas.
- **Uma tela de critérios, três usos.** Chamados, Mudanças e Alocação têm o mesmo modelo: monte Chamados, duplique (botão direito na tela > Duplicar tela) e troque só os filtros e textos.

O formato interno dos apps de tela (arquivos `.pa.yaml`) é só para leitura: editar esses arquivos fora do Studio e carregar de volta não é suportado. Por isso o app não é gerado pronto; o caminho é montar no Studio.

## Parte 4 — Montar as telas

Medidas, cores e estados de cada tela estão no [handoff](docs/handoff.md). Esta parte diz a ordem de montagem e as fórmulas que ligam cada controle às listas.

**Ordem de montagem**

1. **Configurações e tokens.** Cole os tokens do handoff em `App.Formulas` e a fórmula de `OnStart` da Parte 2.
2. **Telas vazias com os nomes certos.** Crie sete telas: Home, Time de Basis, Chamados, Mudanças, Alocação, Incidentes e FAQ. O leitor de tela anuncia o nome da tela ao abrir, por isso nomes legíveis. Nas fórmulas, nome com espaço ou acento vai entre aspas simples: `'Time de Basis'`, `'Mudanças'`.
3. **Topo (header e menu) na Home.** Monte num contêiner e, quando estiver pronto, copie e cole o contêiner nas outras seis telas.
4. **Time de Basis.** É a tela mais difícil (galeria, formulário, ações de administrador). Se ela funcionar, o resto é mais simples.
5. **Home**, com avisos, serviços e o cartão do plantonista.
6. **Chamados**, depois Duplicar tela para Mudanças e Alocação, trocando filtros e textos.
7. **Incidentes**, copiando o cartão do plantonista da Home.
8. **FAQ.**

### Topo (em todas as telas)

| Controle | Propriedade | Fórmula |
| --- | --- | --- |
| Nome do usuário | `Text` | `User().FullName` |
| Foto do usuário | `Image` | `User().Image` |
| Galeria horizontal do menu | `Items` | ver abaixo |
| Item do menu | `OnSelect` | `Navigate(ThisItem.Tela, ScreenTransition.Fade)` |
| Item do menu | `Color` | `If(ThisItem.Tela = App.ActiveScreen, clrPrimaryInk, clrMuted)` |

```
Table(
    {Rotulo: "Home", Tela: Home},
    {Rotulo: "Time", Tela: 'Time de Basis'},
    {Rotulo: "Chamados", Tela: Chamados},
    {Rotulo: "Mudanças", Tela: 'Mudanças'},
    {Rotulo: "Alocação", Tela: 'Alocação'},
    {Rotulo: "Incidentes", Tela: Incidentes},
    {Rotulo: "FAQ", Tela: FAQ}
)
```

O handoff sugere um componente para o topo. A navegação de dentro de um componente não foi confirmada; para começar, o contêiner copiado é o caminho seguro. Mudou o menu, cole de novo nas sete telas.

### Time de Basis

| Controle | Propriedade | Fórmula |
| --- | --- | --- |
| Busca (`txtBusca`) | — | Caixa de texto, sem fórmula |
| Especialidade (`ddEsp`) | `Items` | `["Todas", "BTP", "S/4HANA", "Integration Suite", "Identity", "HANA DB", "ECC"]` |
| Galeria (`galMembros`) | `Items` | ver abaixo |
| Botão Adicionar pessoa | `Visible` / `OnSelect` | `varIsAdmin` / `NewForm(frmMembro); Set(varFormAberto, true)` |
| Botão Editar (na galeria) | `Visible` / `OnSelect` | `varIsAdmin` / `EditForm(frmMembro); Set(varFormAberto, true)` |
| Botão Desativar (na galeria) | `Text` / `OnSelect` | `If(ThisItem.Ativo, "Desativar", "Reativar")` / ver abaixo |
| Botão Chamar no Teams | `OnSelect` | `Launch("https://teams.microsoft.com/l/chat/0/0?users=" & ThisItem.Email)` |
| Formulário (`frmMembro`) | `DataSource` / `Item` / `Visible` | `Membros` / `galMembros.Selected` / `varFormAberto` |
| Botão Salvar | `OnSelect` | `Set(varModo, frmMembro.Mode); SubmitForm(frmMembro)` |
| Botão Cancelar | `OnSelect` | `ResetForm(frmMembro); Set(varFormAberto, false)` |
| Formulário | `OnSuccess` / `OnFailure` | ver abaixo |

Galeria:

```
SortByColumns(
    Filter(Membros,
        (Ativo || varIsAdmin)
        && StartsWith(Nome, txtBusca.Text)
        && (ddEsp.Selected.Value = "Todas" || Especialidade.Value = ddEsp.Selected.Value)
    ),
    "Ordem", SortOrder.Ascending
)
```

Botão Desativar, com a trava do plantonista:

```
With({estavaAtivo: ThisItem.Ativo, nome: ThisItem.Nome},
    If(
        estavaAtivo && !IsBlank(LookUp(Plantao, Fim >= Now() && Plantonista.Id = ThisItem.ID)),
        Notify(nome & " está como plantonista do final de semana. Troque o plantonista antes de desativar.", NotificationType.Warning),
        Patch(Membros, ThisItem, {Ativo: !estavaAtivo});
        Notify(If(estavaAtivo, nome & " não aparece mais para os usuários. Para voltar, use Reativar.", nome & " voltou a aparecer para os usuários."), NotificationType.Success)
    )
)
```

Formulário, `OnSuccess` e `OnFailure`:

```
// OnSuccess
Set(varFormAberto, false);
Notify(If(varModo = FormMode.New, "Pessoa adicionada: ", "Dados atualizados: ") & Self.LastSubmit.Nome, NotificationType.Success)

// OnFailure
Notify("Não foi possível salvar. Tente de novo.", NotificationType.Error)
```

No formulário, deixe visíveis Nome, Cargo, Especialidade, Email, Horario e Foto, com `Required = true` nos quatro de texto. No SharePoint, ponha o valor padrão de Ativo como Sim (Configurações da lista > Ativo), para quem for cadastrado já aparecer.

### Home

| Controle | Propriedade | Fórmula |
| --- | --- | --- |
| Galeria de avisos (`galAvisos`) | `Items` | `Filter(Avisos, DataInicio <= Today() && DataFim >= Today())` |
| Contêiner dos avisos | `Visible` | `!IsEmpty(galAvisos.AllItems)` |
| Etiqueta do aviso | `Text` | `ThisItem.Tipo.Value` |
| Contagem do time | `Text` | `CountRows(Filter(Membros, Ativo)) & " pessoas em 6 especialidades"` |
| Galeria de serviços | `Items` | `SortByColumns(Filter(Servicos, Ativo), "Ordem", SortOrder.Ascending)` |
| Chamada do cartão | `Text` | `ThisItem.Chamada & " →"` |
| Cartão de serviço | `OnSelect` | ver abaixo |

```
Navigate(
    Switch(ThisItem.TelaDestino.Value,
        "Chamados", Chamados,
        "Mudancas", 'Mudanças',
        "Alocacao", 'Alocação',
        "Incidentes", Incidentes,
        "Time", 'Time de Basis',
        FAQ),
    ScreenTransition.Fade
)
```

O ícone de cada cartão também sai de um `Switch` sobre `ThisItem.TelaDestino.Value`; ao digitar `Icon.` o Studio lista os ícones disponíveis.

### Cartão do plantonista (Home e Incidentes)

| Controle | Propriedade | Fórmula |
| --- | --- | --- |
| Nome | `Text` | `If(IsBlank(varPlantao), "Plantonista ainda não definido para este final de semana.", LookUp(Membros, ID = varPlantao.Plantonista.Id).Nome)` |
| Etiqueta de status | `Text` | `If(!IsBlank(varPlantao) && Now() >= varPlantao.Inicio, "De plantão agora", "Próximo plantão")` |
| Período | `Text` | `"Sexta " & Text(varPlantao.Inicio, "dd/mm") & ", 17h até segunda " & Text(varPlantao.Fim, "dd/mm") & ", 7h"` |
| Chamar no Teams | `OnSelect` | `Launch("https://teams.microsoft.com/l/chat/0/0?users=" & LookUp(Membros, ID = varPlantao.Plantonista.Id).Email)` |
| Lista de pessoas (`ddPlantonista`) | `Items` / `Visible` | `Filter(Membros, Ativo)` / `varIsAdmin`, mostrando a coluna Nome |
| Botão Salvar plantonista | `Visible` / `OnSelect` | `varIsAdmin` / ver abaixo |

Salvar plantonista. Se ainda não existe plantão cadastrado, cria o da próxima sexta (17h até segunda 7h); se existe, só troca a pessoa:

```
If(
    IsBlank(varPlantao),
    With({sexta: DateAdd(Today(), Mod(6 - Weekday(Today()), 7), TimeUnit.Days)},
        Patch(Plantao, Defaults(Plantao), {
            Plantonista: {Id: ddPlantonista.Selected.ID, Value: ddPlantonista.Selected.Nome},
            Inicio: DateAdd(sexta, 17, TimeUnit.Hours),
            Fim: DateAdd(sexta, 79, TimeUnit.Hours)
        })
    ),
    Patch(Plantao, varPlantao, {
        Plantonista: {Id: ddPlantonista.Selected.ID, Value: ddPlantonista.Selected.Nome}
    })
);
Set(varPlantao, First(SortByColumns(Filter(Plantao, Fim >= Now()), "Inicio", SortOrder.Ascending)));
Notify("Plantonista atualizado: " & ddPlantonista.Selected.Nome, NotificationType.Success)
```

Assim cada final de semana vira uma linha na lista Plantao, e o histórico fica guardado.

### Chamados, Mudanças e Alocação

| Controle | Propriedade | Fórmula |
| --- | --- | --- |
| Galeria de critérios (Chamados) | `Items` | `SortByColumns(Filter(Criterios, Ativo && Categoria.Value = "Chamado"), "Ordem", SortOrder.Ascending)` |
| Etiqueta do critério | `Text` | `If(ThisItem.Obrigatorio, "Obrigatório", "Recomendado")` |
| Botão do ServiceNow | `Text` / `OnSelect` | `LookUp(Links, Categoria.Value = "Chamado").Rotulo` / `Launch(LookUp(Links, Categoria.Value = "Chamado").URL)` |
| Abas de Mudanças (controle Tab list) | `Items` | `["Padrão", "Normal", "Emergencial"]`, começando em Normal |
| Galeria de critérios (Mudanças) | `Items` | `SortByColumns(Filter(Criterios, Ativo && Categoria.Value = "Mudanca" && TipoMudanca.Value = tabTipo.Selected.Value), "Ordem", SortOrder.Ascending)` |
| Tabela de janelas (controle Tabela de dados) | `Items` | `SortByColumns(Janelas, "Ordem", SortOrder.Ascending)`, colunas Ambiente, Janela e Prazo (cabeçalho "Abrir até") |

Na Alocação, troque `"Chamado"` por `"Alocacao"` nas fórmulas de critérios e de link; em Mudanças, use `"Mudanca"` no link. As listas fixas ("O que o chamado precisa ter", "Passo a passo") podem ficar como texto no próprio app.

O nome da propriedade que guarda a aba escolhida no controle Tab list não foi confirmado; se `tabTipo.Selected.Value` der erro, digite `tabTipo.` e veja o que o Studio sugere.

### Incidentes

| Controle | Propriedade | Fórmula |
| --- | --- | --- |
| Tabela de severidades (Tabela de dados) | `Items` | `SortByColumns(Severidades, "Ordem", SortOrder.Ascending)` |
| Checklist "Antes de acionar" | `Items` | `SortByColumns(Filter(Criterios, Ativo && Categoria.Value = "Incidente"), "Ordem", SortOrder.Ascending)` |
| Botão do ServiceNow | `OnSelect` | `Launch(LookUp(Links, Categoria.Value = "Incidente").URL)` |
| Cartão do plantonista | — | Copie o contêiner da Home |

### FAQ

| Controle | Propriedade | Fórmula |
| --- | --- | --- |
| Galeria de perguntas | `Items` | `SortByColumns(Filter(FAQ, IsBlank(txtBuscaFaq.Text) \|\| txtBuscaFaq.Text in Pergunta \|\| txtBuscaFaq.Text in Resposta), "Ordem", SortOrder.Ascending)` |
| Botão da pergunta | `OnSelect` | `Set(varFaqAberta, If(varFaqAberta = ThisItem.ID, Blank(), ThisItem.ID))` |
| Botão da pergunta | `AccessibleLabel` | `ThisItem.Pergunta & If(varFaqAberta = ThisItem.ID, ". Expandido", ". Recolhido")` |
| Resposta | `Visible` | `varFaqAberta = ThisItem.ID` |

A busca com `in` mostra o aviso amarelo de delegação. Com poucas dezenas de perguntas, pode ignorar.

## Parte 5 — Publicar, compartilhar e testar

1. **Salve e publique.** No Studio, clique em Salvar e depois em Publicar. Só a versão publicada chega a quem usa; enquanto você só salva, as pessoas continuam vendo a versão anterior.
2. **Compartilhe o app.** Em [make.powerapps.com](https://make.powerapps.com) > Apps, selecione o Portal SAP Basis > Compartilhar. Adicione o grupo do público do portal e o grupo do time de Basis com a permissão Usuário. Dê Coproprietário só para quem vai editar o app no Studio com você.
3. **Confira o SharePoint de novo.** Compartilhar o app não dá acesso às listas. O público precisa de leitura no site Portal Basis e o time de Basis precisa de edição (Parte 1, passo 3).
4. **Teste com alguém de fora do time.** Na primeira vez, o app pede que a pessoa permita a conexão com o SharePoint. Depois disso ela deve ver as telas com conteúdo e nenhum botão de edição.
5. **Teste com alguém do time.** Essa pessoa deve ver Adicionar pessoa, Editar, Desativar e a troca de plantonista, e conseguir salvar.
6. **Divulgue o link.** O link do app fica em Apps > três pontos > Detalhes > Link da Web. Dá para fixar no Teams ou colocar numa página do SharePoint.

**Depois de publicado:** conteúdo (critérios, avisos, FAQ, janelas, links) é editado direto nas listas do SharePoint e aparece no app na próxima vez que alguém abrir, sem republicar. Pessoas e plantonista são editados pelo próprio app. Só mudança de tela ou de fórmula exige Salvar e Publicar de novo.

## Problemas comuns

| O que aparece | Causa provável | O que fazer |
| --- | --- | --- |
| A fórmula colada dá erro de sintaxe | Studio em português usa outros separadores | Troque `,` entre argumentos por `;` e `;` entre ações por `;;`. O app guarda a fórmula de forma neutra; cada pessoa vê os separadores do próprio idioma |
| O conector SharePoint não aparece ou dá erro de política | Política de DLP do ambiente | Peça ao time de Power Platform para liberar o SharePoint nesse ambiente |
| A lista não aparece em Escolher uma lista | Lista criada a partir de modelo, ou nome diferente | Digite o nome em Inserir nome de tabela personalizada |
| Uma pessoa abre o app e as telas vêm vazias | Sem permissão de leitura no site do SharePoint | Coloque o grupo dela em Visitantes do site Portal Basis |
| Alguém do time clica em Salvar e dá erro | Sem permissão de edição no site | Coloque a pessoa no grupo de Membros do site |
| Os botões de administrador não aparecem para alguém do time | O e-mail na lista Membros é diferente do da conta, ou Ativo está como Não | Corrija o e-mail na lista e rode `OnStart` de novo |
| Aparece erro onde deveria aparecer uma especialidade ou categoria | Coluna de escolha usada sem `.Value` | Use `ThisItem.Especialidade.Value` |
| Renomeei uma coluna e o app não achou | O nome interno não muda | Use o nome original nas fórmulas ou crie uma coluna nova |
| Mudei a lista e o app não mostra a coluna nova | O app guarda a estrutura da lista | Dados > três pontos da lista > Atualizar |
| Triângulo amarelo numa fórmula | Aviso de delegação | Com as listas pequenas do portal, pode seguir. Volte a olhar se alguma lista passar de 500 itens |
| As pessoas ainda veem a versão antiga | O app foi salvo, mas não publicado | Clique em Publicar |
| Ao colar um controle, o navegador bloqueia | Permissão de área de transferência | Aceite o pedido do navegador; no Edge, libere `https://make.powerapps.com` para área de transferência |

**O que não foi testado.** As fórmulas deste guia foram escritas a partir da documentação e da demo, sem rodar no Studio, e os nomes de menu podem variar um pouco com o idioma e a versão. Monte a tela Time de Basis primeiro: ela usa a conexão, o formulário, o `Patch` e a variável de administrador. Se ela funcionar, o resto segue o mesmo padrão.

## Fontes

Consultadas em 17/11/2026.

- [Connect to SharePoint from a canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections/connection-sharepoint-online): passos para adicionar a lista, tipos de coluna e delegação.
- [Share a canvas app with your organization](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/share-app): compartilhamento, grupos de segurança e permissões das fontes de dados.
- [Create a list based on a spreadsheet](https://support.microsoft.com/en-us/sharepoint/lists/data-and-lists/create-a-list-based-on-a-spreadsheet): criar lista a partir do Excel.
- [Use code view for canvas app controls](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/code-view): copiar e colar controles.
- [Source code files for canvas apps (pa.yaml)](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/power-apps-yaml): por que o app não é gerado fora do Studio.
- [Build global support into canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/global-apps): separadores de fórmula por idioma.
- [Power Apps code apps overview](https://learn.microsoft.com/en-us/power-apps/developer/code-apps/overview) e [anúncio de disponibilidade geral](https://microsoft.com/en-us/power-platform/blog/power-apps/generally-available-host-and-run-code-apps-in-power-apps): licença e requisitos dos code apps.
- [Overview of connectors for canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections-list): conectores padrão sem licença especial.
