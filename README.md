# Controle de Devoluções — Abra

Painel que cruza **Protocolo de Coleta** e **Tratativas Transportadora**, expondo gargalos de SLA e o responsável por cada caso.

Este repositório contém só o **código do app** (HTML/JS/CSS). Nenhum dado de cliente (CPF, nome, telefone, endereço) fica versionado aqui — os casos reais existem apenas no Firestore do projeto Firebase, protegido por regra de acesso.

## Stack

- App estático em `public/index.html` (sem build step)
- Firebase Firestore — banco de dados dos casos
- Firebase Storage — histórico de arquivos importados
- Firebase Auth (Google, domínio `@abracadabra.com.br`) — controla quem acessa
- Firebase Hosting — publica o app

## Rodar localmente

```bash
firebase emulators:start
# ou, para só servir o estático sem emuladores:
npx serve public
```

## Deploy

```bash
firebase deploy --project abra-devolucoes
```

## Importar dados

Não há script de importação neste repositório de propósito — os dados reais nunca devem tocar o Git.
Use a aba **"Importar / Base"** dentro do próprio painel (depois de logado com uma conta `@abracadabra.com.br`) para subir os arquivos do Innovaro (Protocolo de Coleta `.csv` e Tratativas Transportadora `.xlsx`). O painel identifica o tipo sozinho e grava direto no Firestore.

## Segurança

- `firestore.rules` e `storage.rules` restringem leitura/escrita a contas Google do domínio `@abracadabra.com.br`.
- O `FIREBASE_CONFIG` embutido no HTML não é segredo — é a configuração pública do SDK cliente; a segurança de fato está nas regras acima.

## Aba Perdas

Menu **Perdas** (Panorama · Perdas Cliente · Perdas Transportadora). Alimentada automaticamente pela importação do arquivo de **Tratativas Transportadora** do Innovaro: casos com tipo `Perdas Cliente`, `Perdas Cliente C/ Reenvio` e `Perdas Transportadora`.

- Motivo classificado por palavras-chave na descrição (ajustável por caso, no detalhe, e gravado como `motivo_manual`).
- Valor registrado = `VALOR_TITULO`; transportadora = `TIPO_SAIDA_NOVA_SAIDA` (fallback `TIPOSAIDA`, `NUMERO`).
- Perdas não saem do controle quando somem de um arquivo novo (são histórico mensal).
- "Gerar relatório" abre a impressão (PDF) só da aba atual; "Copiar resumo" gera texto para e-mail.

## Perdas por canal e valor estimado

- Canal **Marketplace** = usuários `Thairiny` e `João` (coluna USUARIO); **Relacionamento** = todos os demais. Seletor no topo da aba Perdas.
- O dashboard mostra o **Valor total estimado** das perdas (título → nota de saída → unitário × qtd).

## Controle de Situações

Menu **Controle → Controle de Situações**. Cada situação do Innovaro tem uma classe — **Pendente** (conta SLA), **Finalizada** (não gera atraso) ou **Desconsiderar** (fora do controle, ex.: Cancelada 1–4) — e um SLA em dias, editáveis na tabela ou por planilha (`Situação; Classe; SLA (dias)`). As regras ficam no Firestore (`config/sla_situacoes`). Protocolo de Coleta começa com 20 dias.

## Indicadores por transportadora

Menu **Controle → Indicadores por transportadora**. Cada caso (Pendente + Finalizada; Cancelada* e Perdas ficam fora) é uma tarefa criada na data da solicitação. Mostra tarefas no período, taxa de atendimento (Finalizadas ÷ total), SLA médio das finalizadas e em aberto hoje, por transportadora e por mês. Nos casos em aberto o time escolhe o **motivo da pendência** (No prazo / Relacionamento / Transporte / Cliente), gravado em `cases/{id}.motivo_pend` e refletido em tempo real. O SLA médio usa `finalizado_em`, registrado na importação em que o caso passa a Finalizado.

## Padrão visual e importação

Protocolo de Coleta, Tratativas e Controle de Situações usam o mesmo cabeçalho/estatísticas e a mesma barra de filtros das Perdas. Cada aba tem o botão **Importar planilha**; qualquer importação atualiza o painel inteiro. As Perdas mostram também o valor do mês e o acumulado de janeiro até o mês atual. O painel de Tratativas lista só situações Pendentes; Finalizadas e canceladas seguem nos indicadores.

## Canais: Marketplace x Relacionamento

O canal é identificado pelo **usuário responsável** (coluna USUARIO). Por padrão, usuários que começam com `thairiny` ou `joao` são **Marketplace**; todos os outros são **Relacionamento**. A lista é editável em Controle de Situações → Canal → "Definir usuários do Marketplace" (salva em `config/canais`) e vale também para as Perdas.

## SLA de Apontamento

Menu **Controle → SLA de Apontamento**. Quatro tópicos (Recolhimento depois de entregue, Recolhimento SP cancelamento, Tratativas transportadora, Troca SP mesmo produto/rota emergencial), cada um com a tabela de prazos por situação (`SLA_TXT` no código): prazo 0 = visível, mas fora do SLA; dias corridos ou úteis (feriados nacionais 2026 em `SLA_FERIADOS`); base de contagem = criação, programação ou entrada na situação. O tópico de cada caso vem da coluna CLASSE do Innovaro (mapeamento ajustável na própria aba). A data de entrada na situação (`sit_desde`) só é conhecida quando a situação muda entre duas importações; antes disso o atraso é estimado (marcado com `~`).

## Dashboard

Página única (sem abas): faixa de números + gráficos (coleta reversa, atendimento por mês, perdas por mês, SLA de apontamento, tratativas por grupo) + lista "Atenção agora". Tudo clicável para abrir o detalhe. O antigo "Protocolo de Coleta" agora se chama **Coleta Reversa** na interface (a situação do Innovaro continua com o nome original).

## A pagar e Não retornou

Aba própria (menu **Transportadora**) para as situações *Transportadora a pagar* (1 e 2) e *Produto Não Retornou* (1 e 2), sem índice de atraso. Esses casos não aparecem no Controle de Situações, no SLA de Apontamento nem em Tratativas por grupo. Perdas também ficam fora do SLA (têm aba própria). *Conferência Expedição* é etapa da Logística: visível, mas sem SLA.

## Canais e motivo de apontamento

Canais por usuário: Relacionamento (padrão), Marketplace (Thairiny, João) e Logística (Dayane Costa), editáveis em "Definir usuários por canal" (`config/canais`). No SLA de Apontamento cada caso tem o motivo de não ter atualizado a tarefa (`motivo_apont`), com filtro. No Controle de Situações, pendências criadas antes de 01/07/2026 contam como finalizadas.

## Andamento na Coleta Reversa

Em Atrasados, Em risco e Todos há a coluna **Andamento**, ao lado de Situação: texto livre (com sugestões) para registrar o andamento de cada caso pendente. Fica salvo no caso (ndamento) e vai no CSV e no detalhe.

## Andamento, data de atualização e totais

Coluna **Andamento** (texto livre com sugestões) + **Andamento atualizado em** (data em que a equipe atualizou; botão ✓ hoje confirma a revisão sem mudar o texto; verde = hoje, âmbar = até 2 dias, vermelho = mais antigo). Não é data do Innovaro. Vale para Atrasados, Em risco, Todos (Coleta Reversa) e para as abas Transportadora a pagar / Produto não retornou (agora separadas). 'Todos' lista todas as coletas da planilha (inclui no CD e canceladas) e o total aparece no topo.

## Andamento define o prazo; previsão de coleta

O texto do **Andamento** manda no prazo do caso: contendo 'no prazo' o caso sai de Atrasados/Em risco e vai para No prazo (marcado com ✎); 'em risco' e 'atrasado' fazem o contrário; negações ('fora do prazo') são ignoradas. Apagar ou trocar o texto devolve o prazo calculado pela data. A coluna **Previsão de coleta** guarda a data que a transportadora informou (campo previsao_coleta, manual) e mostra se já venceu.

## Andamento move o caso entre as abas

O texto do Andamento define a aba do caso na Coleta Reversa: 'no prazo', 'em risco', 'atrasado', 'coleta realizada' (ou 'aguardando chegada no CD'), 'recebido no CD' e 'cancelada'. Tudo é recalculado na hora, em todo o painel, e marcado com ✎. Trocar ou apagar o texto devolve o caso para o cálculo normal. 'Todos' sempre lista todas as coletas da planilha. Coleta realizada também tem as colunas de andamento/previsão.

## Protocolo Hello e andamento no SLA

Coluna **Protocolo Hello** (nº de coleta, campo editável) nas abas da Coleta Reversa: só clientes Hello têm campo; os demais mostram '—'. A busca também encontra pelo protocolo. Na lista do **SLA de Apontamento** (inclui NF-e Emitida) há Andamento / situação editável com data de atualização e o Protocolo Hello.

## Controle de Situações: coluna F, tarefas em aberto e de/para

- Importar o CSV do Controle de Situações lê a coluna **em andamento** (F) como andamento / motivo da pendência de cada caso (o que for digitado no painel prevalece sobre a planilha).
- Importar a planilha **Tarefas em aberto - recol cliente** (aba Base) enriquece os casos já existentes: último apontamento vira data de finalização (SLA médio) ou data de entrada na situação (SLA de Apontamento), e traz n. coleta / motivo / NFE pendente / unidade quando preenchidos.
- De/para do tipo de saída → transportadora (tabela da aba Resumo) em SAIDA_MAE; 'Não saiu' (acerto de estoque) e tipos sem de/para ficam fora dos indicadores. Perdas entram como finalizadas, como na planilha de controle.

## Planilha base: Controle de Situações

O CSV 'Controle de Situações' é a base do painel. Ao importar, quem não está mais no arquivo sai do painel (concluído automaticamente), mas só dentro do mesmo universo: mesma CLASSE do Innovaro ou, em casos antigos sem classe, o mesmo fluxo do SLA. Tratativas Transportadora não são afetadas. A planilha 'Tarefas em aberto' é só modelo/enriquecimento. A aba mostra qual planilha está valendo.

## Logística no Controle de Situações

Regra automática por situação (LOG_SITS no código): *Recol P/ Acomp Cliente*, *Recol P/Acomp Transportad* e *Recol P/Acomp Transp 2* são da Logística (responsável Dayane.Costa), qualquer que seja o usuário da planilha. Elas saem dos números e da lista principal de casos em aberto e aparecem num bloco próprio embaixo, com andamento editável. Novos filtros em casos em aberto: **Situação do caso** e **Responsável**. Cada andamento registra quem editou (e-mail logado) e a data.

## Motivo da pendência e registro da equipe

No Controle de Situações o motivo da pendência é exatamente o texto da coluna F ('em andamento') da planilha; os filtros, o gráfico e o quadro de pendências usam esses mesmos textos (sem texto: 'Sem informação'). Cada andamento registra quem atualizou (nome, a partir do e-mail logado; a primeira edição pede o nome, salvo em config/usuarios), a data e um histórico das últimas 10 alterações (visível no detalhe do caso). Andamentos que vêm da planilha ficam em nome de quem importou.

## Dados integrados entre as abas

Andamento, data/nome da atualização, previsão de coleta, protocolo Hello e motivo da pendência são um dado só do caso: editar em qualquer aba vale para todas, inclusive para cópias do mesmo caso com a mesma chave (coleta e tratativa). **Andamento** = texto livre (coluna F da planilha); **Motivo da pendência** (última coluna de todas as tabelas de casos) = lista fixa, preenchida automaticamente por andamento e situação, e editável (volta ao automático pela primeira opção). As buscas existem em todas as listas de casos (inclusive Histórico e Atrasos por região) e as abas da Coleta Reversa filtram também por andamento.

## SLA reinicia com a atualização; Logística ampliada

No SLA de Apontamento, atualizar o andamento (ou marcar '✓ hoje') reinicia o prazo do caso: sai de atrasado e só volta se o prazo passar de novo sem nova atualização. A Logística (LOG_SITS) agora cobre Recol P/ Acomp Cliente, Recol P/Acomp Transportad / Transp 2, Recol Acomp C/Reenvio Tra e Cobrança Realizada (1 e 2); o bloco da Logística tem filtro por situação. 'Sem andamento' = caso em aberto sem texto na coluna F.

## Usuários e acessos (administração)

Menu **Administração → Usuários e acessos** (só para administradores; padrão: admin1@abracadabra.com.br, definido no código e nas regras do banco). O administrador cria o login (e-mail @abracadabra.com.br) por uma sessão secundária do Firebase, para não perder a própria sessão, recebe uma senha provisória (mostrada uma vez) e pode enviar e-mail para a pessoa criar a própria senha. Por usuário: papel (usuário/administrador), abas visíveis, pode editar, pode importar, ativo. Perfis rápidos: acesso total, Logística, Perdas/Financeiro e somente consulta. Contas antigas entram na lista no primeiro acesso com acesso total. Os perfis ficam em usuarios/{uid}.

Limites: a restrição por aba, editar e importar vale na tela; o banco bloqueia a LEITURA de contas desativadas e só administradores mexem em usuarios. Isolar dados por área (para que ninguém consiga ler outra aba) exigiria separar os dados em coleções por área. Usuários não são excluídos do Firebase Auth pelo painel (só desativados).

## Filtros, detalhamento e desempenho

- Dashboard filtrável por ano, mês, transportadora e canal: números, gráficos e a lista 'Atenção agora' seguem o recorte. SLA de Apontamento também filtra por transportadora e canal. Janeiro a junho aparecem mês a mês no Controle (continuam contados como finalizados).
- Clicar nos quadradinhos dos indicadores (Dashboard, Controle, SLA, A pagar/Não retornou, Perdas) abre a lista dos casos por trás do número, com busca, ordenação, CSV e clique para abrir o caso; os cartões de transportadora e canal têm 'ver casos'.
- Desempenho: só a aba aberta é desenhada; o cálculo é reaproveitado até os dados mudarem (DATA_VER); buscas com atraso de 180 ms; tabelas limitadas a 400 linhas.
- SLA médio precisa da data de finalização: importe uma vez a planilha 'Tarefas em aberto' (xlsx).
- A cada publicação trocar const BUILD em public/index.html (abas abertas avisam 'Atualizar agora').

## Cruzamento Controle x Tarefas, Histórico e Média

- Importar o CSV do Controle de Situações (coluna **Andamento** ou 'em andamento') atualiza o andamento dos casos quando a PLANILHA muda de um dia para o outro; o que a equipe digitou no painel fica protegido até a planilha trazer um valor novo. O andamento continua editável.
- Importar a planilha de tarefas (**Tarefa….csv** com Último Apontamento / Criada / média, ou o xlsx 'Tarefas em aberto') cruza por chave: grava ultimo_apontamento, media_dias, finalizado_em (encerrados) e sit_desde (em aberto). A coluna **Média (dias)** aparece no Controle e a aba **Média e cruzamento** detalha por situação e transportadora.
- **Histórico** = banco de casos encerrados que nunca é apagado: Finalizado, Cancelado, Saiu da planilha e Perda (as perdas também ficam na aba Perdas). Busca por cliente/NF/CPF/situação/andamento e filtros por estado, ano e transportadora.
- Casos que saem da planilha sem finalizar deixam o Controle e vão para o Histórico.

## Status do caso editável e SLA por mês (14/10/2026)
- Controle de Situações, bloco Logística e Histórico: coluna **Status do caso** (Automático / Em aberto / Finalizado / Cancelado) em todas as linhas, inclusive as já atendidas. Campo `status_manual` no caso; vale também na Coleta Reversa, nos Perdas e no Histórico (Em aberto reabre o caso). Andamento e Motivo da pendência agora também são editáveis nos casos atendidos.
- Nova tabela **SLA médio por mês de criação** (abaixo do gráfico mensal): criadas, finalizadas, % atendimento, SLA médio das finalizadas, média de dias de todas as tarefas e dos casos em aberto. Assim outubro aparece mesmo com poucas finalizadas.

## Melhorias de design do Controle (14/10/2026)
- **Faixa de alertas** no topo do Controle: abertos há 60+ dias, 30 a 59 dias, sem andamento (clicáveis, filtram a lista) e a média de dias do mês atual contra o anterior.
- **Dias coloridos** na lista (verde < 15, âmbar 15–29, vermelho 30+ para casos em aberto) e coluna **Δ vs mês anterior** na tabela de SLA por mês (▲ pior, ▼ melhor).
- **Colunas** ▾: esconder/mostrar colunas da lista (preferência guardada no navegador); no celular as menos importantes já saem sozinhas.
- **Visões**: filtros prontos e **💾 Salvar visão** com nome (guardadas no navegador de quem salvou).
- **Linha do tempo** no detalhe do caso: andamentos, mudanças de status, motivo e “✓ hoje”, com quem e quando (campo `alt_hist`, últimos 15).

## SLA Transportadora (14/10/2026)
- **Nova aba Coleta Reversa → SLA Transportadora.** Prazo de 20 dias corridos da programação do protocolo até a chegada no CD (romaneio de entrada). Mostra média/mediana, % no prazo, a caminho, atrasados, ranking por transportadora, chegadas por mês, funil (criação → protocolo → coleta no cliente → CD) e lista de casos com farol.
- **Previsão no CD sempre preenchida:** a informada vale; sem ela o painel estima = programação + mediana da transportadora nos últimos 90 dias (selo “estimada”).
- **Datas gravadas na importação:** `recebido_cd_em` (primeira importação com romaneio), `recolhido_em` (virou “Prod Recolhido no Cliente”), `sit_desde` na troca de aba; também editáveis na tabela. A primeira importação depois desta versão é a linha de base; antes disso a chegada aparece como “aprox.”.
- **Controle de Situações:** colunas “Previsão no CD” e “Além da previsão”, alerta “Coleta além da previsão no CD”, linha de SLA de coleta nos cards por transportadora e item no detalhe do caso.

## Atraso por etapa no SLA Transportadora (15/10/2026)
- **Etapa 1: criação da tarefa → protocolo de coleta.** Prazo máximo de 3 dias (`CONFIG.PRAZO_PROTOCOLO_DIAS`, definido pela equipe em 16/10/2026). **Etapa 2: protocolo → chegada no CD**, prazo de 20 dias (casos a caminho contam os dias já passados).
- Aba SLA Transportadora: bloco "Atraso por etapa" (% fora do prazo e atraso médio de cada etapa, a caminho já atrasados), filtro "Atraso por etapa", colunas "Criação → Protocolo" e "Atraso até o CD" na lista, 3 colunas novas no ranking e no CSV.
- Controle de Situações: coluna "Atraso SLA coleta" (protocolo +N d / CD +N d), linha de "protocolo fora do prazo" nos cards por transportadora e as duas etapas no detalhe do caso.

## SLA da coleta no topo do Controle de Situações (16/10/2026)
- Faixa "SLA da coleta — transportadora" logo abaixo do cabeçalho de indicadores: % fora do prazo da etapa 1 (criação → protocolo, máx. 3 dias) e da etapa 2 (protocolo → CD, 20 dias corridos), com atraso médio e quantos seguem em aberto, mais as duas médias. Os dois primeiros cartões filtram a lista (alertas `atrp` e `atrcd`) e há atalhos nas visões prontas. Acompanha os filtros do Controle (ano, mês, transportadora, canal...).

## Importação: Andamento da planilha com aviso e escolha (20/10/2026)
- A importação agora mostra no final quantos Andamentos foram atualizados pela planilha, quantos ficaram como no painel e quantos vieram sem texto; avisa se a coluna "Andamento" não for encontrada (aceita variações do nome).
- Quando a planilha traz um Andamento diferente do painel mas o painel guarda o que a equipe digitou (planilha igual à última importação, ou primeira vez que a coluna chega), o painel pergunta se deve **atualizar com a planilha** (com a data de hoje) ou manter o painel, em vez de decidir sozinho.

## Perdas finalizadas no Histórico (20/10/2026)
- Perdas contam como **Finalizado** no Histórico (o cartão "Perdas" continua, filtrando as que também estão na aba Perdas). A aba Perdas segue alimentada por todas as linhas de Perdas da planilha. A mudança de "Coleta realizada" feita no mesmo dia foi desfeita a pedido (as abas de Coleta Reversa voltaram ao comportamento anterior).

## Importação: terceiro formato da planilha de tarefas (20/10/2026)
- O arquivo "Tarefa (data_hora).xlsx" com colunas **Chave | Situação | Entidade | Último Apontamento | Programação | Data | Hora** passa a ser aceito. Cruza por chave com os casos do painel, grava o último apontamento (e a data desde que o caso está na situação) e calcula a média de dias = Data (criação) → Último Apontamento, já que esse formato não traz a coluna de média. Antes o painel respondia "faltam CHAVE e/ou SITUACAO" porque só reconhecia o Controle de Situações e os dois formatos antigos de tarefas.

## Importação: "Apontamentos de Tarefas" (21/10/2026)
- Formato aceito: planilha com uma linha por movimentação (colunas `chave`, `Apontamento`, `Data`, `Hora`, `Recurso`, `Situação`, `Observação`...). O painel rastreia as colunas **chave, Data, Hora e a última coluna "Situação"** e, por tarefa, grava: `criada_em` (situação Criada), `protocolo_em` (primeira movimentação "Protocolo de Coleta" = data em que o protocolo foi incluído), `recolhido_em` (primeira "Produto Recolhido no Cliente"), último apontamento, início da situação atual (`sit_desde`), média de dias (criação → último apontamento) e `finalizado_em` quando a última situação é de encerramento.
- **SLA Transportadora** passa a usar `protocolo_em` como início dos 20 dias e `criada_em` como início da etapa 1 (antes: coluna PROGRAMACAO do Controle, que só coincide com a data do protocolo em ~10% dos casos). O funil "Protocolo → Coleta no cliente" passa a ter dados reais. A chegada no CD continua vindo do romaneio de entrada do Controle (esse histórico não registra a chegada); a data "aprox." só vale se for posterior à coleta.

## SLA de Apontamento por setor e regra central pelo Andamento (22/10/2026)
- **Andamento manda no destino do caso, em todas as abas** (`andClasse`): "perdas…" → só a aba Perdas (sai de Coleta Reversa, Tratativas, SLA); "cancelada…" → Histórico (Cancelado) e sai das listas abertas; "finalizada…" → sai das listas abertas. No Controle, cancelada e perdas contam como finalizadas. Status manual "Em aberto" reabre o caso.
- **SLA de Apontamento:** Protocolo de Coleta = **20 dias úteis** (contados da data real de inclusão do protocolo, `protocolo_em`, quando houver) e NF-e Emitida = **3 dias úteis**. Finalizados (ex.: Prod Recolhido no Cliente, ~500 casos do "Fora do SLA"), cancelados e perdas não entram mais.
- **Uma seção por setor, uma abaixo da outra:** Logística, Relacionamento e Marketplace, cada uma com a tabela por situação e a lista de casos. Acesso por setor: no cadastro de usuários há as abas "SLA de Apontamento · só Logística / Relacionamento / Marketplace" (a aba "todos os setores" libera as três). A restrição é de tela; os dados continuam sob o mesmo controle de acesso ao banco.
- **Importação:** só a situação "Protocolo de Coleta" vira coleta. Antes, num arquivo com muitos protocolos, situações desconhecidas (Agendada, Em Atendimento, Realizado — Troca SP) eram tratadas como coleta e perdiam a situação, por isso o tópico Troca SP não aparecia. A mensagem final da importação agora lista as classes lidas (ex.: "Classes: Recolhimento por Transportador (583), Troca SP… (40)").

## "Criada" aberta pela Logística segue com a Ana Motta (22/10/2026)
- Situação **Criada** cujo usuário é da Logística (Dayane.Costa) deixa de contar como Logística: entra no **Relacionamento**, com **Ana Motta** como responsável (`RESP_CRIADA_LOG`) e a observação "criada por Dayane.Costa". Vale para Controle, SLA de Apontamento e exportações; as outras situações da Dayane (ex.: NF-e Emitida) continuam na Logística.
- Controle de Situações ganhou o bloco **"Criadas pela Logística — para a Ana Motta atualizar"** (Andamento, Motivo e Status editáveis ali mesmo), com **📋 Copiar lista para encaminhar** (mensagem pronta com cliente, NF, data e andamento) e **Exportar CSV**. A seção Relacionamento do SLA tem o mesmo atalho de cópia.
- A Ana precisa de login no painel (Administração → Novo usuário) para que o andamento fique registrado com o nome dela.

## Histórico reúne todos os encerrados (22/10/2026)
- **Perdas** ficam na aba Perdas e também no **Histórico como Finalizado** (perda é caso encerrado: a mercadoria foi perdida). Vale para perda pela situação (Perdas Cliente…) e pelo Andamento ("perdas…"), em tratativas e em linhas de coleta.
- Histórico = Finalizados (inclui perdas, Prod Recolhido no Cliente, recebidos no CD, Andamento "Finalizada") + Cancelados + "Saiu da planilha", pesquisável por cliente, NF, CPF, situação e andamento.
- Correção: linha de **coleta** com Andamento "Finalizada" agora também sai das listas abertas e vai ao Histórico (antes só tratativas faziam isso).

## Setores separados pela situação; Logística por último (22/10/2026)
- **Logística = situações que só a Dayane atualiza**: Cobrança Realizada (e 2), Recol P/ Acomp Cliente, Recol P/ Acomp Transportadora (e 2), Mercadoria Danificada (e 2) e Recol Acomp C/ Reenvio. Essas linhas vão sempre para a Logística, **com a Dayane como responsável** ("aberta por <usuário da planilha>" aparece embaixo), seja qual for o usuário da planilha.
- **Todas as outras situações são do Relacionamento** (ou Marketplace, pela lista de usuários). Usuário da Logística em situação do Relacionamento (ex.: NF-e Emitida) conta como Relacionamento; "Criada" aberta pela Dayane vai para a **Ana Motta**.
- **Ordem na tela:** no SLA de Apontamento: Relacionamento → Marketplace → Logística. No Controle de Situações: indicadores do Relacionamento/Marketplace, bloco "Criadas pela Dayane (Ana Motta)" e, por último, o bloco da Logística. O filtro/cartão Logística mostra os números dessas situações.

## Filtro por coluna em todas as tabelas de casos (22/10/2026)
- Toda tabela de casos (tem coluna Cliente) ganhou uma **linha de filtros sob o cabeçalho**: Mês, Transportadora, Situação, Classe, Tipo de saída, Cliente, NF, Responsável, Andamento, Motivo, Status etc. Várias palavras = todas precisam aparecer; a busca ignora acentos e maiúsculas; colunas com poucos valores sugerem as opções. Mostra "Filtro por coluna: X de Y linhas" e o botão "Limpar filtros das colunas".
- Enquanto houver filtro de coluna, o limite de linhas das listas (300/400) é retirado, para achar qualquer caso. Os filtros sobrevivem a novos cálculos e importações. Vale em Controle (inclusive Logística e "Criadas pela Dayane"), SLA de Apontamento, SLA Transportadora, Coleta Reversa, Tratativas, Histórico e Média e cruzamento.
- Para ver quem atrasa mais as atualizações: filtre Responsável (e, no Controle, ordene "Andamento atualizado em" clicando no cabeçalho).

## Andamento "programado" e filtro estilo Excel (22/10/2026)
- **Programado:** quando o Andamento diz "programado/programação", a data de programação da planilha é o dia em que a próxima situação deve andar (ex.: o fiscal emite a NF-e). O painel mostra "📅 programado p/ dd/mm · em N dias / é hoje / venceu há N d" sob o Andamento (em todas as tabelas), o Motivo da pendência automático fica "No prazo" enquanto a data não chegou, e o prazo do SLA de Apontamento passa a contar dessa data (atualizar o andamento não reinicia o prazo). A data vem do Controle (coluna PROGRAMACAO) e, na planilha de tarefas (formato Chave/Situação/Último Apontamento/Programação/Data/Hora), a coluna Programação também alimenta `data_programacao`.
- **Filtro estilo Excel:** cada coluna de toda tabela de casos tem uma setinha ▾ no cabeçalho que abre a lista de valores (com pesquisa e contagem, "Selecionar tudo", OK / Limpar / Cancelar). Filtros de várias colunas se combinam (a lista de cada coluna mostra só o que sobrou dos outros filtros); a coluna filtrada fica destacada e a tabela mostra "Filtro em N colunas: X de Y linhas". Enquanto houver filtro (ou a lista aberta) o limite de 300 linhas é retirado.

## Tratativas Transportadora no layout do Controle; Barrar Entrega na Logística (22/10/2026)
- **"Barrar Entrega Seguir Rec" (e "Barrar Entrega e seguir Recolhimento") é da Logística**: vai para a Logística com a Dayane como responsável, no Controle, no SLA de Apontamento e na aba Tratativas.
- **Aba Tratativas por grupo refeita no mesmo layout do Controle de Situações:** indicadores no topo, barra de filtros (Período, Transportadora, Canal, **Grupo**, Situação, Responsável, Estado, Andamento, Motivo), cartões por canal, lista principal com as mesmas colunas (mais "Grupo"), bloco "Relacionamento — Criadas pela Dayane (Ana Motta)" e, por último, o bloco da Logística. Filtro estilo Excel em todas as tabelas.
- **A Logística não entra nos números** da aba (nem no "Em aberto" nem no contador do menu): fica só no último quadro. A "Criada" aberta pela Dayane aparece no bloco da Ana Motta, igual ao Controle.
- Importação continua por arquivo: Controle (depois de entregue), Tratativas Transportadora e Apontamentos alimentam os mesmos casos pela chave; cada aba mostra a sua visão com o mesmo padrão.

## Uma tabela de casos por setor; sem o bloco "Criadas pela Dayane" (22/10/2026)
- **Controle de Situações e Tratativas Transportadora** agora têm uma tabela de casos para cada setor, nesta ordem: **Relacionamento**, **Marketplace** e, por último, **Logística** (o SLA de Apontamento já era assim). Cada tabela tem as mesmas colunas, o filtro estilo Excel e o menu de colunas.
- **Removido** o bloco/tópico "Criadas pela Dayane — Ana Motta atualizar" (e o botão de copiar lista). A "Criada" aberta pela Dayane fica **dentro da tabela do Relacionamento**, com o Responsável "Ana Motta" e a observação "criada por Dayane.Costa" embaixo.
- Textos enxutos na aba Tratativas: o cartão "Em aberto" não tem mais a descrição "sem a Logística".

## Barrar Entrega Seguir Rec volta ao Relacionamento (27/10/2026)
- **"Barrar Entrega Seguir Rec" é atualizada pelo Relacionamento** (muda o apontamento para o próximo passo); só os passos seguintes (Recol P/ Acomp Transportadora, Recol Acomp C/ Reenvio…) são da Logística. Corrige a regra de 22/10, que a tinha colocado na Logística (a lista `LOG_SITS` não tem mais as situações Barrar).
- **SLA de Apontamento:** na coluna "Próximos passos" cada passo que pertence à Logística aparece marcado com "(Logística)".

## Motivo da pendência "Marketplace" no automático (28/10/2026)
- Novo motivo **Marketplace** (lista de motivos, filtros do Controle/SLA/Tratativas e seletor de cada caso). O motivo automático acompanha o que está no **Andamento**: "MP", "aguardando MP", "marketplace", "market place" ou "mkt" → Marketplace; "logística" → Logística; "relacionamento" → Relacionamento (e os demais de antes: fiscal, cliente, transportadora…). Assim o Andamento e o Motivo não se contradizem, e o SLA/pendências do Marketplace aparecem pelo motivo. Escolher o motivo manualmente continua valendo sobre o automático.

## Andamento manda nas abas; importação automática; previsão da transportadora (03/11/2026)
- **Coleta Reversa: o Andamento decide a aba.** Antes o número de romaneio de entrada (planilha) mandava o caso para o Histórico mesmo com Andamento "No prazo" ou "Coleta realizada" (no arquivo de 14/10, 10 dos 18 protocolos). Agora, havendo Andamento escrito, ele decide (No prazo, Em risco, Atrasados, Coleta realizada, Cancelada…); o romaneio só decide quando não há Andamento, ou quando o Andamento diz recebido/finalizada. Os números das abas passam a bater com o Andamento (teste: "No prazo" 10 de 10, "Coleta realizada" 2 de 2).
- **Importação automática do Andamento, sem perguntas:** a planilha é a base de trabalho. Texto diferente do painel → vira o andamento (o anterior fica no histórico do caso); texto igual → reconfirmado. Nos dois casos a **data de registro do andamento passa a ser a da importação** (`ANDAMENTO_REVALIDA`, mude para `false` para datar só quando o texto mudar). Atenção: atualizar o andamento reinicia o prazo do SLA de Apontamento.
- **SLA de Apontamento:** casos com Andamento "No prazo" não entram (não são atraso).
- **Controle de Situações:** a coluna passou a se chamar "Previsão da transportadora" e mostra só a data **informada pela transportadora** (campo Previsão de coleta); a estimativa pela mediana fica apenas na aba SLA Transportadora. O alerta "Coleta além da previsão" usa só a data informada.

## Desfazer passo a passo (04/11/2026)
- Botão **↶ Desfazer (N)** no topo (e **Ctrl+Z** fora de campos de texto): cada alteração feita no painel — status do caso, andamento (inclusive "✓ hoje"), motivo da pendência, previsão de coleta, protocolo Hello, datas de coleta/chegada — guarda o estado anterior e pode ser desfeita em sequência, da mais recente para a mais antiga (até 50 passos). Vale também para as cópias do caso nas outras abas (mesma chave).
- Os avisos de sucesso de uma edição ganham o botão **Desfazer**. O botão mostra o que será desfeito (ex.: "Status do caso — Fulano").
- Cada pessoa desfaz só as próprias alterações; a pilha fica guardada no navegador por 24 h (sobrevive a recarregar a página). Importações de planilha não entram nessa pilha (a importação tem o próprio "Desfazer" para casos que saíram do controle).

## "Criada" pela Dayane segue com a Patrícia Maia (05/11/2026)
- A situação **Criada** aberta pela Dayane (Logística) continua no Relacionamento, agora com **Patrícia Maia** como responsável (antes: Ana Motta), com a observação "criada por Dayane.Costa". Constante `RESP_CRIADA_LOG` no código.

## Visual: cubo da Abra, Natal temporário e filtros mais limpos (10/11/2026)
- **Cubo do cabeçalho** agora usa os logos da marca (Abra Cadabra e Abra Casa, arquivos `logo_abracadabra.png` / `logo_abracasa.png` em `public/`) e gira.
- **Tema de Natal (temporário)** só nas abas **Controle de Situações** e **SLA de Apontamento**: cabeçalho vermelho/verde com luzes piscando, neve no cabeçalho e cartões de indicadores natalinos. Liga/desliga pelo botão 🎄 do topo e se desativa sozinho em 07/01/2027 (`NATAL_ATE`). Respeita "reduzir movimento" do sistema (sem neve).
- **Filtros do Controle e das Tratativas mais limpos:** com "Em aberto" os chips mostram só o número de casos abertos, os chips sem casos ficam escondidos atrás de "+ N sem casos", visual de pílulas com contagem e menos texto. **Motivo da pendência** sempre mostra Marketplace, Transporte, Relacionamento, No prazo e Logística (Logística = casos do setor Logística).
- **Cartão "Em aberto hoje"** do Controle mostra a divisão por Marketplace, Transporte, Relacionamento, No prazo e Logística.

## SLA da coleta, Natal em todas as abas (10/11/2026)
- SLA da coleta: caso já finalizado no Controle sem data de chegada no CD agora aparece como "Encerrado" e fica fora da etapa 2 (antes contava como a caminho e atrasado, inflando % e atraso médio).
- Cartões novos no topo de Controle de Situações: etapa 1 (Criação → Protocolo, 3 dias) e etapa 2 (Protocolo → CD, 20 dias corridos), com barra, médias e "Como ler estes números".
- Tema de Natal em todas as abas (até 07/01/2027), com duende na cordinha e Papai Noel no trenó no cabeçalho. Botão "🎄 Natal" liga/desliga.

- Natal agora liga ja na primeira aba ao abrir o painel.

- SLA da coleta: voltaram os 4 indices (2 cartoes de % fora do prazo + 2 de media criacao->protocolo e protocolo->CD).

- Revisao: "A caminho / aguardando" e a ficha do caso na aba SLA Transportadora passaram a tratar os Encerrados sem chegada (novo contador). Natal: trenó com renas e duende em SVG.

- Natal: renas agora vao na frente do trenó (sentido do voo).

- Controle de Situacoes: removido o texto "Base: planilha... ultima importacao" do topo; "Em aberto hoje" mostra Marketplace/Transporte/Relacionamento/No prazo/Logistica em quadradinhos dentro do cartao.

- Controle de Situacoes: cartoes principais compactos; motivos (Marketplace/Transporte/Relacionamento/No prazo/Logistica) em pilulas pequenas numa faixa abaixo deles.

- Controle de Situacoes: pilulas de motivo clicaveis (filtram os casos em aberto, varias ao mesmo tempo; Logistica filtra o canal; botao limpar).

- SLA da coleta: os 2 cartoes de media abrem a aba SLA Transportadora; filtro ativo dos cartoes 1/2 mostra aviso com botao limpar (antes os indicadores pareciam vazios sem explicacao).

## Ajustes de 11/11/2026
- Dashboard: "Painel de devoluções" (visão geral) agora fica acima dos filtros; filtros viraram 4 seletores (ano, mês, transportadora, canal) com o resumo embaixo; duende sentado no canto da visão geral (só no tema Natal).
- Controle de Situações: o gráfico "SLA médio por mês de criação" passou para depois dos demais gráficos; clicar nos motivos, canais, transportadoras, alertas e na rosca de motivos rola direto até a lista de casos.
- SLA de Apontamento: clicar no número vermelho de atraso (na linha da situação ou no título do setor) filtra e desce até a lista de casos.
- Temas: o botão do cabeçalho virou "Tema" (menu Padrão / Natal). Natal deixa a lateral verde/vermelha e troca o azul de destaque por vermelho; Padrão volta ao azul original. Para uma nova festividade: incluir uma linha em `TEMAS` e o CSS `body.<id>` em index.html. Preferência fica no navegador de cada pessoa.
- Cubo da Abra: translúcido, com brilho e núcleo dourado.

## Extravios — lembrete de cobrança (11/11/2026)
- Nova aba **Extravios (cobrança)** (menu Transportadora) com badge vermelho dos casos a cobrar.
- Entram casos em Reenvio S Recol Transp Pg, Transportadora a pagar e Produto não retornou (com 2) cujo andamento/situação/classe cita "extravio".
- Prazo da transportadora para liquidar, a partir do campo **Extravio acatado em** (preenchido na própria aba): Total = 45 dias corridos; demais = 60 dias úteis (feriados de `SLA_FERIADOS`). Sem a data, usa a 1ª menção a extravio no histórico do andamento (marcada com ~).
- Status: Cobrar (vencido), Vence hoje/em breve (até 5 dias), No prazo, Sem data, Cobrado. **✓ Cobrei hoje** silencia o caso por 7 dias.
- Lembrete (toast) uma vez por dia ao abrir o painel, se houver casos vencidos. Campos gravados no caso: `extravio_acatado_em`, `extravio_cobrado_em` (desfazer funciona).

## Dashboard clicável, cubo e Marketplace (11/11/2026)
- Dashboard: clicar em qualquer ponto da coluna/linha dos gráficos abre a aba certa (Atendimento por mês abre o Controle já no mês clicado; Perdas, SLA e Tratativas idem); cada cartão ganhou o botão "Abrir ↗" e o cursor vira mão.
- Cubo da Abra: o nome "ABRA" nas faces ficou mais nítido (sem o véu translúcido sobre o logo).
- Marketplace neutro: textos e exemplos não citam mais pessoas que saíram. Quem saiu continua na lista de usuários do canal só para os casos antigos seguirem no Marketplace com o responsável original; novas pessoas entram em "Usuários por canal".

## Extravios, busca direta e SLA da coleta (11/11/2026, tarde)
- Extravios: Total 45 dias úteis e demais 60 dias úteis, contados só da data informada em "Extravio acatado em" (sem estimativa: caso sem data fica em "Sem data"). Quando o prazo chega: faixa vermelha no topo, número no menu, título da aba com 🔔 e lembrete ao abrir. "Cobrei hoje" (ou a data da cobrança) recomeça o prazo a partir da cobrança. Feriados de 2027 incluídos em `SLA_FERIADOS`.
- Busca: Ctrl+K e as buscas dentro das abas abrem o caso direto (Enter vai ao 1º caso; CPF/NF/nome com um único resultado abre sozinho); a busca rápida agora inclui os casos do Controle.
- SLA da coleta: cada caso mostra de onde vem a data do protocolo (real = planilha de apontamentos; "~ programação" = aproximação). Novos filtros "Data do protocolo" e "Ano" na aba SLA Transportadora, cartões da etapa 1 separados por origem da data e botões "Ver os N casos…" no Controle que abrem a lista completa já filtrada (`csVer`).

## Extravios por andamento e busca em todo o painel (11/11/2026, noite)
- Qualquer caso cujo andamento/situação cita extravio (`ehExtravio`), ou que já tem "Extravio acatado em", vai direto para a aba Extravios (`EXTR_ALL`), seja de que canal for. Ele sai da Coleta Reversa, Controle, SLA de Apontamento, Tratativas e das abas Transportadora a pagar / Produto não retornou.
- Prazo: Total 45 d.u., demais 60 d.u., a partir da data do acatamento; 1ª cobrança na data de vencimento (ex.: Total acatado em 04/11/2026 -> 11/01/2027). Lembrete `EXTR_AVISO` = 5 dias úteis antes (e de novo no dia): faixa no topo, badge no menu, 🔔 no título e toast. "Cobrei hoje" recomeça o prazo.
- Busca rápida (Ctrl+K / "Buscar"): procura em todas as bases do painel (inclui Extravios, Controle, a pagar/não retornou, histórico, perdas), aceita CPF/NF com ou sem pontuação e abre o caso sozinha quando só há um resultado (4+ caracteres).

## Extravios: correção da contagem (11/11/2026, noite)
- Causa dos "cobrar agora" falsos: a data foi digitada com ano de 2 dígitos e ficou 0026 (prazo vencido há ~6000 dias). Agora o ano de 2 dígitos vira 2026, datas impossíveis são recusadas e o campo só aceita 2024–2035.
- A transportadora do extravio pode ser escolhida por caso (Automática / Total 45 d.u. / Outra 60 d.u.), porque o "tipo de saída" (ex.: Hello - I9) nem sempre é quem acata o extravio.
- Fluxo simplificado: acatamento -> data de cobrança (+45/+60 d.u.) -> aviso 5 d.u. antes e no dia. Removidos "Última cobrança" e "Cobrei hoje"; novo botão "✓ Liquidado" tira o caso dos avisos.
- Casos duplicados (mesmo cliente como coleta e tratativa) agora aparecem uma vez só.

## Arquivos separados, SLA em dias úteis e ajustes (18/11/2026)
- **Cada arquivo no seu lugar:** o painel separa pela CLASSE do arquivo (`slaFluxoDe`). Aba **Controle de Situações** = casos do arquivo "Recolhimento depois de entregue" (e demais fluxos), `IND_CTRL`; aba **Tratativas** = só o arquivo "Tratativas", `IND_TRAT`. Antes as duas bases entravam juntas porque situações como "Criada" e "Perdas Cliente" existem nos dois arquivos. Dashboard, Média e Histórico continuam olhando tudo.
- Aba Tratativas: removido o filtro por grupo. Controle: removidas as faixas de alertas (60+ dias, 30 a 59, sem andamento etc.).
- Controle: novo bloco **Atendimento mês a mês** (criadas, % de atendimento, atendidas no prazo = finalizadas em até `SLA` dias); "SLA médio por mês de criação" ficou recolhido.
- "Por canal de atendimento" virou **Por equipe responsável** (e "Canal" -> "Equipe" nos filtros); "Dayane" saiu dos textos e o responsável da Logística é a equipe (`LOG_RESP`).
- Menu: títulos dos grupos (Visão geral, Coleta reversa, Controle...) com destaque.
- **SLA da coleta em dias úteis** (sem sábado, domingo e feriado; `slaDifDias`), e a etapa 2 conta da **programação** da planilha (`ini2`), com o protocolo só como alternativa.

- Controle de Situacoes: removido o bloco "SLA da coleta" (cartoes, botoes "Ver os N casos" e "Como ler"); o SLA da coleta segue completo na aba SLA Transportadora.

## Motivo Financeiro e caso que não some (19/11/2026)
- Novo motivo **Financeiro**: andamento com "Total bloqueado" (ou "financeiro") vira pendência financeira automaticamente; "Fiscal" fica só para fiscal/NF-e. Aparece nas opções do motivo, nos quadradinhos "Em aberto por motivo" e nos filtros.
- Ao mudar o motivo de um caso (Controle, Tratativas ou SLA de Apontamento), ele **continua na lista** mesmo com filtro de motivo ligado (`MOT_PIN`), até você mudar de filtro ou recarregar. Mudar o motivo nunca finaliza o caso: ele só sai da lista aberta quando for finalizado.

## Extravio em duas fases, "a pagar" e arquivos separados (19/11/2026, tarde)
- **Transportadora a pagar:** qualquer situação com "Transp Pg" / "Transp Pag" / "Transportadora a pagar" (inclui Reenvio S Recol Transp Pg e Cli Canc Ped - Transp Pag) vai para essa aba (`nrKey`). Saem das outras abas e do SLA de Apontamento.
- **Extravios, nova lógica:** fase 1 **Busca** (20 dias úteis; "Extravio reportado em" -> "Busca até"); se a mercadoria for encontrada, botão "Mercadoria encontrada" devolve o caso ao fluxo normal; sem retorno, segue a indenização; quando a transportadora acata ("Acatou em"), fase 2 **Pagamento** (60 dias úteis, todas as transportadoras); "Pagamento recebido" encerra. Casos que já tinham a data de acatamento entram direto na fase 2. Aviso 5 d.u. antes de cada prazo e no vencimento (faixa, menu, 🔔, lembrete). Constantes: `EXTR_BUSCA_DU`, `EXTR_PAG_DU`, `EXTR_AVISO`. Campos: `extravio_inicio_em`, `extravio_acatado_em`, `extravio_status` (encontrado/pago).
- **Arquivos separados:** o arquivo "Tratativas" não gera mais coletas (linha com CLASSE Tratativas e situação Protocolo de Coleta fica na aba Tratativas); a Coleta Reversa e o Controle vêm do arquivo "depois de entregue".

## Cada situação no arquivo certo (19/11/2026, fim da tarde)
- A **situação** manda no destino, mesmo que a coluna CLASSE venha igual nos dois arquivos (`TRAT_RX` / `DEPOIS_RX`):
  - Arquivo "depois de entregue": Protocolo de Coleta, Prod Recolhido no Cliente, NF-e Emitida, Recolhimento P/Cancelamento, Recol P/ Troca -> Controle e Coleta Reversa.
  - Arquivo "Tratativas": Cobrança Realizada, De Acordo, Fora de Perfil, Mercadoria Danificada, Prod Entreg Cli Seg Rec, Recol Acomp C/Reenvio, Recol P/ Acomp (Cliente/Transportadora), Barrar Entrega, Conferência Expedição… -> aba Tratativas.
  - Situações que existem nos dois arquivos (Criada, Perdas Cliente) seguem a CLASSE; Perdas vão para as abas de Perdas.
  - Transp Pg / Transportadora a pagar -> aba Transportadora a pagar; Produto Não Retornou -> sua aba; extravio -> aba Extravios.
- O Dashboard passou a contar "Tratativas pendentes" só com o arquivo Tratativas.

## Busca até o caso, previsão da planilha, perfil Relacionamento, conferência (25/11/2026)
- **Busca (Ctrl+K e campos das abas):** leva até a **aba onde o caso está** (Coleta Reversa, Controle, Tratativas, Transportadora a pagar, Extravios, Histórico, Perdas), filtra por NF/CPF/nome e destaca a linha. O painel lateral só abre ao clicar na linha (`irAoCaso`). Quando não há acesso à aba, abre o painel lateral.
- **Previsão de coleta pela planilha:** o importador lê a coluna de previsão (título com "PREVIS…" ou coluna sem título logo ao lado do "Em andamento") e grava em `previsao_coleta` (origem `planilha`). O que for digitado no painel (`previsao_origem: 'manual'`) não é sobrescrito. O resumo da importação informa quantos casos receberam previsão.
- **Perfil "Relacionamento"** (Adm > Perfil rápido): vê Dashboard, Coleta Reversa, Controle, Média, SLA de Apontamento, Tratativas e Perdas; não vê Análise (região, histórico, tipos), Extravios/a pagar nem Adm; **edita andamento, motivo e previsão só em Coleta Reversa, Tratativas e SLA de Apontamento** (`editarAbas`, `EDIT_ABAS_REL`).
- **Janeiro a novembro:** clicar num mês (gráficos, cartões, tabela) passa o filtro para "Todas", mostrando também os casos já finalizados do mês.
- **Aba Tratativas:** caixa "Conferência: para onde foi cada caso do arquivo Tratativas" (pendências, Logística, finalizados, a pagar, não retornou, extravios, perdas, arquivo "depois"), para explicar qualquer número que pareça zerado.

## Finalizados, Recurso, SLA com diagnóstico, previsão nas coletas e aba Lojas (02/12/2026)
- **Fora de Perfil / De Acordo:** situação ou andamento com esses textos contam como finalizados e ficam só no Histórico (`SIT_CLASSE_PADRAO`, `andClasse`, `histEstado`).
- **Recurso (código do produto):** o importador lê a coluna RECURSO e o painel lateral mostra "Recurso (código do produto)"; a busca também acha pelo código. Entra nos casos a cada importação.
- **SLA de Apontamento:** nova faixa de diagnóstico (casos lidos, com prazo, em atraso, o que ficou de fora e por quê). Como a importação reconfirma o andamento (`ANDAMENTO_REVALIDA`) e isso reinicia o prazo, o painel mostra quantos atrasos haveria se só a mudança real do andamento contasse e permite escolher a regra (`SLA_SO_MUDANCA`, guardada em `config/sla_apontamento`). Padrão: regra antiga (reconfirmação reinicia).
- **Coleta Reversa:** dias úteis (sem sábado, domingo e feriado) e, quando o caso tem **previsão da transportadora** (coluna da planilha "depois" ou digitada), ela é o prazo: previsão vencida = Atrasado, faltando até 6 dias = Em risco, senão No prazo. Sem previsão vale o prazo de 20 dias úteis. A importação avisa quando não encontra a coluna de previsão e lista as colunas do arquivo.
- **Nova aba "Monitoramento de Devoluções Loja"** (menu Lojas, estrutura inicial): cadastro manual de casos (cliente, CPF, NF, Recurso, loja, data da solicitação), prazo de 10 dias úteis (`LOJA_PRAZO_DU`) para a Hello coletar e levar ao CD, status (aguardando coleta, coletado, em atraso, divergência, recebido no CD), datas editáveis (coletado pela Hello, recebido no CD pela Logística) e divergências. As três fontes (planilha de devoluções, planilha da Hello, validação da Logística) estão marcadas como "a integrar". Dados em `cases/loja_*`.

## Login em janela (09/12/2026)
- "Entrar" abre uma janela no centro da tela (antes o formulário ficava escondido no fim do menu lateral, o que parecia que nada acontecia, principalmente dentro da aba do Natasha). Erros de login aparecem em destaque. O login do painel é o e-mail @abracadabra.com.br cadastrado nele, à parte do login do Natasha.

## Entrada pelo Natasha sem segunda senha (09/12/2026)
- Dentro da aba Devoluções do Natasha, o painel pede a sessão ao Natasha (postMessage, só das origens do Natasha) e entra com sessão anônima do Firebase, já com o perfil certo: admin do Natasha vê tudo (menos Administração); Relacionamento (`pedidos`) recebe o perfil Relacionamento. Fora do Natasha, continua o login por e-mail.
- Depende de: (1) ativar o login Anônimo no Firebase Authentication do projeto abra-devolucoes; (2) publicar o firestore.rules novo (sessão anônima lê casos/config/imports e só altera campos de tratativa; importar, apagar, config e usuários continuam só @abracadabra.com.br). Sem isso, o painel cai no login normal.

## Devoluções de loja — Hello (10/12/2026)
A aba "Devoluções Loja" virou o controle completo das devoluções que as lojas entregam à Hello até a confirmação de recebimento no CD.
- **Importação** (quem pode importar, com login @abracadabra.com.br, não pelo Natasha): Relatório de **Acompanhamento** + vários **Relatórios de Faturas** da Hello de uma vez. Pré-visualiza o cruzamento antes de salvar. Reimportar não mexe no que a Logística já preencheu.
- **Cruzamento:** Nota Fiscal x nome do cliente (nome aproximado: o Faturas trunca em 28 letras e há erros de digitação; sem correspondência não se preenche nada). Do Faturas entram **CT-e, frete/comissão, emissão** e a fatura; do Acompanhamento, a **data de envio**. A origem de cada dado aparece nos grupos de colunas (ACOMPANHAMENTO / FATURAS HELLO / LOGÍSTICA / COBRANÇA). Devolução no Faturas = TIPO DOCUMENTO "DEVOLUCAO" ou o texto "devolução" em Observação 1/2/3 e demais colunas, ou CT-e em que o cliente é remetente e o destinatário é o grupo.
- **Datas:** o Acompanhamento tem datas que o Excel leu com **dia e mês trocados** (ex.: 03/08 virou 8/mar). O painel corrige e marca com ⚠ (validado contra a emissão dos CT-es: 74 de 74 casos).
- **Prazo Hello:** 10 dias úteis da data de envio. Classificação: Concluída (só com confirmação da Logística: status Recebido, "Recebida no CD"/"Finalizada" na cobrança ou data de retorno do Acompanhamento), Dentro do prazo, Próxima do vencimento (até 2 d.u.), Prazo vencido (só para envios com menos de 30 dias), **Verificar retorno** (registro antigo ou sem confirmação: não vira atraso), Divergência Hello, Aguardando cobrança, Em cobrança, Sem Faturas no período (a semana do relatório ainda não foi carregada).
- **Divergências** (não consta nas Faturas, só a entrega no Faturas, NF com outro nome) não são tratadas como extravio. Cobrança à Hello: status, data, retorno e última tratativa.
- **Logística:** status do recebimento, data e observações por devolução, e confirmação em lote (seleção de vários).
- Núcleo do cruzamento testado com os arquivos reais (288 envios x ~6.500 CT-es): 224 casados, 9 com outro nome, 8 sem registro, 6 só entrega, 41 em semanas sem Faturas carregadas.

- Devoluções de loja: nova sub-aba **"Importar relatórios da Hello"** dentro da própria aba (ao lado de "Controle das devoluções"). Disponível para admin pelo e-mail e para o **admin do Natasha** (entrada anônima; precisa das regras novas: escrever só `cases/loja_*` e `config/loja_hello`). Relacionamento não importa.

- Devoluções Loja: abas "Controle das devoluções" e "Importar relatórios da Hello" no topo da tela, botões Importar e Exportar CSV no cabeçalho (exportação com as colunas agrupadas por origem). Extravios ganhou Exportar CSV no cabeçalho. Leitura dos relatórios validada com os arquivos reais (Acompanhamento e Faturas).

- Controle de Situações e Tratativas Transportadora: cartão "Importar relatório do Innovaro" visível na própria aba (aceita vários arquivos de uma vez: depois de entregue + tratativas; o sistema detecta o tipo e manda cada caso para a aba certa). Admin do Natasha também importa (regras novas em firestore.rules: coleta_/trat_ e imports).

- Devoluções Loja, aba de importação: ao escolher "Importar relatórios da Hello" a tela abre direto nos campos de arquivo (o cabeçalho some). Faturas da Hello: lista acumulativa (escolher vários de uma vez, repetir para juntar mais, arrastar, tirar um a um, "Limpar escolhas"). Permissão: qualquer acesso que veja a aba e não seja só consulta pode importar.

- Controle de Situações: caso com andamento "Coleta realizada" e motivo Relacionamento permanece na análise e no SLA (não sai por sumir do arquivo nem pela data de corte de 01/07) até o Relacionamento atualizar a tarefa (andamento finalizado/cancelado, status manual ou outro motivo). O motivo automático de "Coleta realizada" passou de Transporte para Relacionamento (continua Transporte se o andamento diz "aguardando CD"). Coleta Reversa não muda: Logística e Relacionamento já editam andamento e motivo nas mesmas abas.

- Controle de Situações: quadro "Responsabilidade da pendência" (Transportadora, Relacionamento, Marketplace, Dentro do prazo, Outros) com em aberto, % do aberto, média de dias e 30+ dias; clicar filtra a lista. Coleta Reversa: filtro "Com quem está" (mesma regra de motivo) em Atrasados, Em risco, No prazo, Coleta realizada e Todos, com contagem por setor; coleta sem andamento passa a mostrar motivo Transporte, igual ao Controle.

- Entrada "Hello x loja" pelo Natasha (papel pedidos_hello): só consulta, só Coleta Reversa (Atrasados, Em risco, No prazo, Coleta realizada, Todos, SLA Transportadora), Tratativas Transportadora e Devoluções Loja, e só casos da Hello (I9). Sem Dashboard, Controle, SLA de Apontamento, Perdas, Histórico ou Administração; não importa nem edita. O shell do Natasha só passa a abrir a aba para esse papel depois do deploy dele.

- Relacionamento (entrada pedidos pelo Natasha e preset): só Coleta Reversa (Atrasados, Em risco, No prazo, Coleta realizada, Todos, SLA Transportadora) e Controle de Situações; edita andamento/motivo/previsão nessas abas. Papai Noel, trenó e duende removidos da tela (tema de Natal segue só nas cores).
