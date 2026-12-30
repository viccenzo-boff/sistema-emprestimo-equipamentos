# Tarefa 14 — Avaliação anônima no fim da retirada

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Tarefa 14 — Avaliação anônima no fim da retirada (concluída):** os sete
itens de
[tarefa-14-avaliacao-retirada.md](../../especificacoes/tarefas/concluidas/tarefa-14-avaliacao-retirada.md)
— os quatro rostos e o QR code na tela de sucesso do tablet, a regra dos 30
dias em `Pessoa.avaliacao_pedida_em`, as tabelas `Avaliacao` e `Configuracao`,
`registrarAvaliacao` e a decisão dentro de `confirmarRetirada`, a aba
**Satisfação** do `/admin/relatorios` (média, respostas, taxa de resposta,
distribuição em quatro barras, dois recortes, "Baixar planilha" em CSV e o
cartão do formulário de sugestões), o `db:demo` com ~68 avaliações, e a wiki
nos dois idiomas. Ela **abriu a `v1.2`**. `tsc`, `lint` e `build` em 0, com as
seis rotas do painel dinâmicas (`ƒ`) e a `/` estática; `mkdocs build --strict`,
`vale docs/` (33 arquivos, 0 erro), `npm run docs:links` (36 páginas, 2943
referências) e `npm run docs:diagramas -- --verificar` em 0. Dependência nova
aprovada: `qrcode` 1.5.4 (mais `@types/qrcode`); o `npm audit` tem os mesmos
8 avisos antes e depois.

A migration foi gerada com `--create-only` contra uma **cópia** do `dev.db`
(o `migrate dev` aplica migration pendente antes de gerar a nova, e havia uma
pendente — ver a fila), lida, e ensaiada na cópia: 16 asserções, os ids das
cinco tabelas preservados, `foreign_key_check` vazio. Verificação em cinco
degraus, tudo contra o `dev-demo.db` da receita do CONTRIBUTING: premissas em
cópia (22 asserções — o truncamento ao dia atravessando o Prisma, a fronteira
dos 30 dias nos dois sentidos, a colisão de id virando P2002 e resolvida na
retentativa, o `updateMany` de uso único, o `groupBy` por nota); HTTP real
contra as três formas de chegar às actions (27 — as quatro recusas de
`registrarAvaliacao` e a quinta válida, `confirmarRetirada` duas vezes no mesmo
dia com a segunda voltando `avaliacao: null`, e a transação que volta atrás
sem carimbar a pessoa); navegador real por CDP no tablet (45 — as duas
orientações, o toque, o auto-fechamento, a URL vazia, o contraste calculado) e
no painel (44 — os números contra o banco, o CSV chegando ao disco e conferido
byte a byte, o formulário nas quatro saídas, a barra de abas em cinco larguras,
o estado vazio); e a leitura visual das sete capturas. O `dev.db` do dono só
recebeu as migrations.

**Decisões da Tarefa 14** (não refazer sem motivo):

- **O `id` da `Avaliacao` é sorteado (`randomInt`, 31 bits), e não
  autoincremento — contra a letra do enunciado, por decisão do dono.** O
  enunciado prescrevia `@default(autoincrement())` e, três parágrafos acima,
  prometia que "quem lê o banco sabe quem foi perguntado naquele dia e quais
  notas saíram naquele dia, não o pareamento". Com id sequencial a promessa
  era falsa sempre que mais de uma pessoa fosse perguntada no dia: a linha
  nasce na mesma transação do `Emprestimo`, então a ordem dos ids no dia D é a
  ordem de `data_retirada` das pessoas com `avaliacao_pedida_em = D` — um
  `ORDER BY` de cada lado e o pareamento sai inteiro. O carimbo com segundos
  foi tirado justamente para impedir isso; o autoincremento era o mesmo
  relógio, disfarçado. Levantado como conflito antes da primeira edição. A
  colisão é conferida antes de inserir (`findUnique`), com a corrida residual
  de duas transações sorteando o mesmo número deixada para a chave primária
  (1 em 2³¹ por retirada). Efeito colateral bem-vindo: o "risco aceito" do id
  chutável caiu de trivial para 1 em 2³¹. **O schema não tem `@default`**, e é
  isso que obriga todo `create` a fornecer o id — o gerador do Prisma ainda
  escreve `AUTOINCREMENT` no DDL do SQLite para todo `Int @id` (conferido no
  SQL gerado), e isso é inofensivo porque nenhuma inserção deixa o id vazio.
- **O CSV sai ordenado por `dia, nota`, nunca por id**, pelo mesmo motivo: a
  ordem de gravação é a única coisa que poderia parear pessoa e nota, e ela
  não sai do banco. `sqlite_sequence` guarda só o maior id — medido — e nada
  sobre a ordem.
- **A aba Satisfação é a segunda, não a quarta** — decisão do dono. Com as
  duas vazias (Ranking, Índice) no meio, a barra ficaria *relatório · vazio ·
  vazio · relatório*, e quem procura o segundo relatório clicaria em dois
  avisos antes de achá-lo. A ordem é a de `ABA_DE_RELATORIO`, e o aviso das
  abas vazias passou a nomear os dois relatórios que existem.
- **A `avaliacao_pedida_em` é decidida por um `updateMany` só**, filtrado pela
  matrícula e pela condição dos 30 dias (nulo ou `lte` hoje − 30), que grava
  hoje e conta linhas: 1 é "pergunte", 0 é "já perguntada". É a trava de
  concorrência de sempre, e é o que faz duas retiradas da mesma pessoa no
  mesmo instante gerarem uma linha só. A fronteira foi medida em cópia: 30
  dias pergunta, 29 não; a segunda retirada do dia não pergunta. A conta é em
  **data local** (`inicioDoDia(hoje, 30)`), e não em milissegundos — com
  horário de verão no meio, as duas divergem em uma hora.
- **`DateTime` truncado a 00:00 local vai e volta igual pelo Prisma** —
  medido: gravado como `2026-09-16T03:00:00.000+00:00` (texto ISO com sufixo
  `+00:00`, a regra da Tarefa 13), lido de volta com o mesmo `getTime()`. Os
  dois campos (`avaliacao_pedida_em` e `Avaliacao.dia`) saem do mesmo
  `inicioDoDia`, e é o que impede os dois lados de discordarem numa virada de
  meia-noite. `diaLocal` produz `AAAA-MM-DD`, que ordena como texto — por isso
  o relatório compara `dia >= "..."` direto no banco.
- **"Últimos 30 dias" é hoje mais os 29 anteriores**, e o número é uma
  constante própria (`JANELA_DO_RELATORIO_DIAS`), separada de
  `INTERVALO_ENTRE_AVALIACOES_DIAS`: os dois valem 30 por coincidência, e mudar
  um não pede mudar o outro.
- **A média é sobre as respondidas, e sai formatada no servidor** ("3,3",
  `Intl` pt-BR com uma casa), pela regra de datas do painel. Sem resposta o
  cartão mostra "—", e não "0,0": zero num intervalo de 1 a 4 é um número que
  não existe. As barras são a fatia entre as **respondidas** (somam 100%); a
  taxa de resposta ao lado é o que lembra que nem todo mundo respondeu.
- **O toque mostra "Obrigado!" antes de a resposta chegar, e uma falha da
  action não aparece na tela.** É uma pesquisa opcional numa tela de um
  segundo; "não foi possível registrar a sua opinião" seria ruído para quem já
  está saindo com o aparelho na mão. A falha vai para o console do servidor. A
  tela volta ao início 1,1 s depois do toque (medido: 1162 ms), e não no fim
  dos 15 s.
- **Salvar a URL em branco apaga a linha, e é o gesto de volta.** O enunciado
  só dizia "valide que é uma URL https://"; sem o caminho de apagar, tirar o
  QR do tablet exigiria o `db:studio`. Quem valida a forma é o `URL` do Node,
  não expressão regular — é o mesmo interpretador que o celular vai usar — e
  só `https:` passa. A recusa foi exercitada com `http://` e sem sessão.
- **O `<form>` da URL tem `key={url}`.** O React 19 limpa o formulário depois
  da action e o campo volta ao `defaultValue`; com a revalidação da rota na
  mesma resposta, a chave amarra o formulário à URL gravada e o campo remonta
  com o valor certo, em vez de depender da ordem entre a limpeza e a
  re-renderização. Conferido no navegador: depois de salvar, o campo mostra a
  URL nova; o segundo envio sem mexer grava o mesmo valor.
- **O QR entra na tela como `<img src="data:image/svg+xml,…">`**, e não como
  SVG embutido por `innerHTML`: uma imagem não executa nada, é dimensionada
  por CSS, e o texto vem da biblioteca, não de quem digitou a URL. O mesmo
  `ImagemQr` serve ao tablet (cliente) e à prévia do painel (servidor). O
  `qrcode` gera `<svg>` com `viewBox` e dois `<path>`, sem `width`/`height`,
  em ~13 ms e ~1,5 KB, determinístico — medido antes de virar desenho. No
  flight do Next a string longa viaja numa linha própria (`N:T<bytes>,…`)
  referenciada como `"$N"`; quem for ler resposta de action por HTTP precisa
  resolver isso, senão o campo chega como `"$3"`.
- **O QR é gerado depois da transação e nunca derruba a retirada.** Os
  empréstimos já estão no nome da pessoa quando ele é montado; uma falha ali
  (URL corrompida no banco) vira `qr: null` com log, e não uma mensagem de
  erro em cima de uma retirada que aconteceu.
- **As linhas do CSV descem no render, e o `import()` do serializador fica
  pela paridade com a Tarefa 9.** O painel lê o banco no render, não por
  ação; o que pesa é o dado, não o código — ~30 bytes por linha, no máximo
  umas cinco por dia útil, numa página aberta uma vez por mês. O CSV é RFC
  4180 (vírgula, `\r\n`), como o enunciado pede; **o Excel em português abre
  isso numa coluna só ao clicar duas vezes**, e a página da wiki diz o caminho
  (Dados → De Texto/CSV). Se isso incomodar, a troca para `;` é uma linha em
  [avaliacoes-csv.ts](../../src/lib/avaliacoes-csv.ts) — decisão de produto.
- **Existem dois âmbares, pela regra dos dois verdes.** O `aviso` do tema é
  âmbar de texto (47%, 7,0:1) e saiu **marrom** como preenchimento de 88 px —
  visto na primeira captura, não estimado. O token novo `ambar` (`#cd6600`,
  3,8:1 com o branco) é o de preenchimento grande, entre o vermelho (7,2:1) e
  o verde da logo (3,0:1) na escala. Contraste calculado no navegador pelo
  pixel do `<canvas>` (o `getComputedStyle` devolve `lab()` neste Chrome):
  7,21 / 3,82 / 3,01 / 5,44.
- **A tela de sucesso mudou de arranjo, e foi medido.** O ícone e o título
  ficaram lado a lado (eram empilhados), o contêiner passou a `max-w-2xl`, e
  os rostos e o QR ficam lado a lado a partir de `sm`. Em **1280x800** o
  documento tem 800 px e o **Concluir** termina em 713 px; em **800x1280**,
  1280 e 953 px; sem QR, 666 px. Alvo do rosto 88x88 (`size-22`), QR 160x160.
  Refaça a medida se entrar mais um item na tela ou se o texto do QR crescer.
- **A quarta aba empurrava a barra para duas linhas em 1024 px — exatamente
  o que a Tarefa 13 mandou medir.** A barra tem 656 px ali e as quatro abas no
  tamanho normal somam 756. Entre `lg` e `xl` a aba usa `text-sm` e
  `px-2.5` (soma 633), e só ali: abaixo de `lg` a barra lateral vira faixa e
  o conteúdo ganha a largura toda; de `xl` para cima sobra espaço. Medido em
  1440, 1366, 1280, 1024 e 900. Refaça se entrar uma quinta aba.
- **O `db:demo` apaga as avaliações que a tela criou**, ao contrário do que
  faz com os empréstimos (limitação registrada na D05). Uma avaliação de
  toque de teste tem id fora da faixa 9001+ e entraria na média da captura
  seguinte. Ele também zera `avaliacao_pedida_em` nas onze pessoas dele — a
  Ana Souza e os outros três do seed ficam como estão, pela regra da D06. As
  ~68 linhas saem de um sorteio determinístico (mulberry32, semente fixa) em
  dias úteis, com as quatro notas presentes e ~20% sem resposta; só o `dia`
  anda com o calendário. A semente foi escolhida entre onze porque a primeira
  não produzia nenhum "Muito ruim". A URL de exemplo é
  `https://sugestoes.example/formulario` — domínio reservado (RFC 2606) para o
  QR da captura publicada não levar a lugar nenhum.
- **Toque no rosto errado não tem desfazer, e a wiki diz isso.** É a
  varredura de reversibilidade: o gesto de ida existe e o de volta não — e não
  pode existir, porque não há como achar "o seu" voto numa linha sem dono. A
  resposta honesta está na §7 da página da retirada: uma nota entre dezenas do
  mês, e o secretário lê médias.
- **`clicarAte` não serve para envio de formulário.** Dois falsos negativos
  na mesma sessão: o auxiliar repete o clique até o efeito aparecer, e um
  envio repetido depois de a action terminar (a) no login acerta o primeiro
  `submit` do painel, que é "Sair do painel", e (b) no cartão da URL manda o
  campo **em branco** (o React 19 limpa o formulário), apagando o que o
  primeiro envio gravou. Envio de formulário não é idempotente: ali é um
  clique e a espera. E `form button` casa primeiro as **teclas do teclado
  numérico** do tablet, que estão dentro do `<form>` — o "clique no
  Continuar" digitava um dígito a mais.
