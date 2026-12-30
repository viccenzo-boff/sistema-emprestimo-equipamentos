# Tarefa 16 — Ranking de Consumo, período e exportação

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Tarefa 16 — Ranking de Consumo, período e exportação (concluída):** os
nove blocos de
[tarefa-16-ranking-de-consumo.md](../../especificacoes/tarefas/concluidas/tarefa-16-ranking-de-consumo.md)
— o seletor de período (Dia · Mês · Ano · Período) acima das abas, com
`?aba=…&de=…&ate=…` na URL; o relatório **Ranking de Consumo** (quatro
cartões, três rankings com barra em linha, o gráfico de retiradas por
categoria); a aba Ocupação obedecendo ao período, com o gráfico "Retiradas por
dia" (grão automático: dia, semana ou mês); os dois componentes de gráfico em
Recharts; a exportação em `.xlsx` gerada no navegador (Consumo com quatro
abas, Ocupação com duas); o `db:demo` com 38 concluídos nos últimos 90 dias;
e a wiki nos dois idiomas com vinte capturas. Dependências novas aprovadas:
`recharts` 3.10.1 e `react-is` 19.2.8, as duas fixadas; `npm audit` com os
mesmos 8 avisos antes e depois. `tsc`, `lint` e `build` em 0, com as seis
rotas do painel dinâmicas (`ƒ`) e a `/` estática; `mkdocs build --strict`,
`vale docs/` (33 arquivos, 0 erro), `npm run docs:links` (36 páginas, 3017
referências) e `npm run docs:diagramas -- --verificar` em 0. Sem migration.

Verificação em seis degraus, tudo contra o `dev-demo.db` e com o `dev.db` do
dono **conferido por md5** no fim (idêntico): premissas por script — a
fronteira do período pelo Prisma nas duas pontas em cópia do banco (6
asserções), o `XLSX.write` de quatro abas indo e voltando (11), a paleta de
seis tons por cálculo (contraste e ΔE sob os três daltonismos), o `react-is`
e o `<input type="date">` do Chrome; a aritmética do relatório contra um
cálculo independente pelo driver (57 asserções, mais 5 com um `CONCLUIDO`
sem baixa plantado e desfeito, e a idempotência do `db:demo` por comparação
estrutural); HTTP real com o login pela via sem JavaScript (26 — os quatro
períodos tortos com o aviso, `aba=constructor` na primeira, e nenhum script
de Recharts/SheetJS no pacote inicial de `/admin` e `/admin/inventario`);
navegador real por CDP (70 — cada unidade do seletor, a folga de digitação, o
Aplicar do intervalo, F5, o seletor de visualização sobrevivendo à recarga, o
tooltip por teclado, os dois downloads lidos de volta pelo `XLSX.read`, o
estado vazio, o aviso, as cinco larguras, o contraste pelo pixel do canvas,
`prefers-reduced-motion`, e as contagens de requisição RSC — zero na troca de
aba, uma na de período); a leitura visual das vinte capturas, que achou três
defeitos que nenhuma asserção viu; e o `build` de produção medido: Recharts
num pedaço de 368 KB e SheetJS num de 375 KB, nenhum entre os 430 KB comuns
nem referenciado pelas outras telas.

**Decisões da Tarefa 16** (não refazer sem motivo):

- **O aposentado entra no ranking por equipamento se tiver retirada no
  período, contra a letra do enunciado ("Inativo não entra").** Um relatório
  do ano inteiro cobre meses em que ele ainda circulava; escondê-lo faria a
  soma das linhas não fechar com o cartão nem com a tabela por categoria, sem
  erro em lugar nenhum. Sem retirada, ele fica de fora — o "nunca sai da
  prateleira" vale só para quem está em circulação. Levantado como conflito
  antes da primeira edição; decisão do dono. O `db:demo` tem uma retirada do
  `NOTE-10` de propósito, para a linha "Inativo" aparecer na captura.
- **A aba Satisfação ganhou uma linha de texto ("Esta aba não usa o período
  acima: os dois recortes são fixos."), embora a §0 a declarasse intocada.**
  O seletor fica acima de todas as abas, e quem escolheu "agosto" leria os
  dois recortes como de agosto. Nenhum número, botão ou consulta mudou.
  Decisão do dono.
- **`react-is` entrou como dependência direta, fixada em 19.2.8, e isso não
  estava no enunciado.** O Recharts declara `react-is` como peer, e o `npm`
  satisfez a faixa com a `16.13.1` que já estava na árvore do ESLint. Com
  React 19 isso é um desencontro silencioso: o `isFragment` da 16 compara
  `$$typeof` com `react.element`, e o React 19 marca elementos como
  `react.transitional.element` — provado por script, um `<Fragment>` de
  verdade voltava `false`. O Recharts o usa para achatar filhos do gráfico. O
  próprio README do Recharts diz "react-is needs to match the version of your
  installed react". `npm ls react-is` mostra a 19 no topo e a 16 só sob o
  `prop-types` do ESLint.
- **O `change` do `<input type="date">` dispara a cada tecla no Chrome, e o
  seletor aplica com folga de 500 ms.** Medido em página descartável por
  CDP, Chrome pt-BR: digitar "03" no dia dispara `input`+`change` com valor
  vazio (inválido) e depois com `2026-09-03`; digitar "10" no campo de mês
  navegaria para janeiro e depois outubro. O campo aplica só valor válido
  dentro de `min`/`max` (`min` em 2020-01-01 para "0002", o ano a meio
  caminho de 2026, ficar inválido) e depois de 500 ms sem tecla; o calendário
  aplica num clique. Não é debounce de rede — é de dedo.
- **A unidade em edição é estado local; a unidade aplicada é derivada da
  URL.** O enunciado manda derivar; derivar sozinho não deixaria clicar em
  "Período" e editar dois campos sem navegar. O seletor é remontado por `key`
  a cada período aplicado, então o estado local nasce do período novo. O
  estado neutro em um gesto já existe: o item "Relatórios" do menu leva a
  `/admin/relatorios` sem parâmetros.
- **Ano no `<select>`: do ano da primeira retirada ao corrente, contínuo,
  por um `aggregate` de mínimo.** Não é `strftime` em SQL cru: o texto gravado
  é UTC, e uma retirada às 23h de 31 de dezembro cairia no ano seguinte.
- **O `$queryRaw` re-serializa a coluna `DateTime` com `Z`**, e o texto
  gravado no arquivo continua sendo `+00:00` (lido pelo driver, sem o Prisma
  no meio). A regra da Tarefa 13 continua valendo; quem quiser ver o formato
  gravado precisa ler pelo `better-sqlite3`, senão vê a re-serialização.
- **`abaDaUrl` mora em `tipos.ts`, e não em `AbasDeRelatorios.tsx`.** Export
  de módulo `"use client"` chamado de um Server Component não é função, é
  referência de cliente — a página chama isso no servidor.
- **O nome do arquivo exportado é montado no botão, dentro do mesmo
  `import()` do SheetJS.** A primeira versão o montava no `RelatorioDeConsumo`
  (servidor), importando `exportar-xlsx.ts` — que importa o SheetJS
  estaticamente: 1 MB no servidor por causa de uma função de string.
- **As cores dos gráficos são hex, com o token ao lado.** O Recharts escreve
  a cor no atributo `fill` do SVG, e `var()` não resolve em atributo de
  apresentação. Os seis tons estão em
  [cores-de-grafico.ts](../../src/lib/cores-de-grafico.ts) com a tabela medida:
  todos ≥ 3,8:1 sobre branco, cada um com uma cor de rótulo a ≥ 4,5:1
  (branco em cinco, `tinta` sobre o âmbar), e separação mínima de 10,6 (ΔE
  OKLab × 100) entre vizinhos sob protanopia, deuteranopia e tritanopia — o
  par verde/vinho sob deuteranopia. **Refaça o cálculo se trocar um tom ou a
  ordem**: a separação é entre vizinhos. Texto de eixo e legenda em
  `tinta-suave` por `formatter`, porque o Recharts pinta cada item da legenda
  com a cor da série — e a legenda é ordenada pela ordem das fatias
  (`itemSorter`), não alfabética, que é o padrão.
- **O rótulo direto da pizza é posicionado à mão, a 60% do raio.** O `x`/`y`
  que o Recharts entrega ao `label` ficam **fora** da fatia (é a posição do
  rótulo externo padrão): branco ali some sobre o cartão. Foi achado na
  leitura visual — a asserção de contraste "rótulo × fatia" passou com o
  rótulo invisível, porque media contra a fatia e não contra o que estava
  atrás do texto.
- **O Recharts não desenha retângulo para barra de valor zero.** Contar
  `.recharts-bar-rectangle` dá os dias **com** retirada, não os dias; quem
  precisar do número de baldes conta as marcas do eixo ou a tabela gêmea.
  Custou três falsos negativos no roteiro.
- **O foco de teclado do `accessibilityLayer` fica no `<svg>`
  (`.recharts-surface`, `tabindex=0`), não no `div.recharts-wrapper`.** Com o
  foco no lugar certo, `ArrowRight` abre o tooltip ("Notebook 7 retiradas
  47% do total") — medido.
- **O gráfico em painel `hidden` nasce com largura 100 e se ajusta ao
  aparecer.** O `responsive` do Recharts 3 usa `ResizeObserver` no invólucro;
  medido: 100 px enquanto oculto, 982 px depois do clique na aba, sem erro de
  console. Não precisa montar sob condição.
- **A preferência de gráfico é lida por `useSyncExternalStore` com retrato de
  servidor no padrão**, e o evento `storage` é disparado à mão em `escolher`
  (ele não dispara na própria aba). Zero erros de hidratação com a preferência
  divergindo do servidor — medido. Um mapa em memória guarda a escolha da
  visita quando o `localStorage` recusa a escrita.
- **`min-w-0` no `<main>` da `CascaAdmin` — defeito antigo, commit próprio.**
  Em 1024 px a página rolava na horizontal (1131 px no relatório, **1266 no
  inventário**, que a tarefa não tocou): item flex tem `min-width: auto`, e o
  `main` não encolhia abaixo do `min-w` das tabelas — o `overflow-x-auto` de
  dentro nunca chegava a rolar. As medições anteriores de "sem rolagem" eram
  de páginas sem tabela. Com a classe, 1024 nos dois e os contêineres rolando
  sozinhos.
- **A tabela por categoria fica ao lado do gráfico numa grade 2fr/3fr a
  partir de `xl`.** Ao meio, os 1024 px do conteúdo deixavam a última coluna
  rolando escondida (visto na captura). `min-w-0` nos filhos da grade.
- **O campo de mês tem `w-60`; o de dia, `w-44`.** "setembro de 2026" mais o
  ícone do calendário não cabem em 11 rem — cortado na primeira captura.
- **Cinco larguras medidas com a linha do seletor:** 1440, 1366, 1280, 1024 e
  900 px sem rolagem horizontal e com as quatro abas em uma linha; em 1024 a
  barra tem 656 px (o mesmo número da Tarefa 14) e as abas começam em 320 px.
  A linha do seletor tem 92 px (56 do controle mais a frase "Mostrando …").
  Refaça se entrar uma quinta aba ou mais um controle na linha.
- **As capturas foram renumeradas pela ordem de aparição na página**, como a
  D06 fixou: três sobreviveram por `git mv` (esgotado, formulário, satisfação
  vazia), o resto foi refeito ou é novo. Vinte imagens.
- **A planilha da ocupação nomeia a segunda aba pelo grão** ("Retiradas por
  semana" quando o período tem mais de 31 dias), e não pelo literal
  "Retiradas por dia" do enunciado — o nome é o título do gráfico, e mentir
  no nome da aba é pior que divergir do enunciado. No período padrão (um mês)
  sai "Retiradas por dia".
- **O CONTRIBUTING agora registra que a faixa de ids do `db:demo` é
  9001–9048 e que a sequência do SQLite avança junto.** Um empréstimo criado
  pela tela num banco de captura nasce em 9049.
