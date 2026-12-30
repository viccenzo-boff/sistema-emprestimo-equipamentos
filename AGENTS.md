<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- Conteúdo abaixo é do projeto. O bloco acima é gerenciado pelo `next dev`;
     não escreva nada entre os marcadores BEGIN/END. -->

## Sistema de Empréstimo de Equipamentos — Unoesc

MVP para empréstimo de notebooks, tablets e extensões, rodando em rede local no
computador do secretário. Duas frentes: `/` (tablet, retirada e devolução) e
`/admin` (desktop, secretário).

**A especificação é [`especificacoes/spec.md`](especificacoes/spec.md) e ela
manda.** Esse é o caminho canônico — a spec morou na raiz até 2026-08-27 e foi
para `especificacoes/` na reorganização documental; se você lembra dela como
`spec.md` na raiz, a memória está velha. Leia por inteiro antes de mexer em
qualquer coisa — escopo, fluxos e regras de negócio estão lá.

**A wiki tem especificação própria:
[`especificacoes/spec-wiki.md`](especificacoes/spec-wiki.md).** Ela manda sobre
`docs/` e sobre a série `tarefa-doc-NN`; em conflito, a `spec.md` vence — a wiki
descreve o sistema, não o define.

**Onde mora cada documento** (reorganização de 2026-08-27):

| Caminho | O que é |
| --- | --- |
| [`especificacoes/spec.md`](especificacoes/spec.md) | A base arquitetural. Manda sobre o sistema inteiro. |
| [`especificacoes/spec-wiki.md`](especificacoes/spec-wiki.md) | Manda sobre `docs/` e sobre a série `tarefa-doc-NN`. |
| [`especificacoes/tarefas/pendentes/`](especificacoes/tarefas/pendentes/) | Enunciado de tarefa ainda **não** executada. Hoje, só a Tarefa 20. |
| [`especificacoes/tarefas/concluidas/`](especificacoes/tarefas/concluidas/) | Enunciados já executados, guardados como histórico. Não são fonte de trabalho novo. |
| [`especificacoes/historico/`](especificacoes/historico/) | Diário do projeto: um arquivo por tarefa, com decisões, medições e armadilhas. **Leia só o que a tarefa pedir.** |
| `docs/` | A wiki publicada pelo MkDocs. **Enunciado de tarefa nunca entra aqui** — o Vale lintaria e o MkDocs publicaria. |

Enunciado novo nasce em `especificacoes/tarefas/pendentes/` e é movido para
`concluidas/` quando a tarefa fecha. A raiz do repositório fica com os quatro
arquivos que as ferramentas exigem lá: `README.md`, `CLAUDE.md`, `AGENTS.md` e
`CONTRIBUTING.md`.

### Fila de trabalho — "faça a próxima tarefa" quer dizer isto

O dono abre a sessão só com esse prompt; esta seção é a resposta. Último estado
registrado: 2026-09-23. **Confirme com o dono antes de agir**, porque a entrega
pode já ter acontecido.

1. **Tarefa 19 — Tela cheia no tablet:** feita; faltava o dono testar no iPad.
2. **Entrega à coordenação:** não é tarefa de código. Houve uma instalação lá em
   2026-09-23 e o resultado não é conhecido. Quem responde é o `diagnostico.cmd`
   rodado naquela máquina.
3. **[Tarefa 20 — HTTPS na rede local](especificacoes/tarefas/pendentes/tarefa-20-https-na-rede-local.md):**
   só **depois** da entrega. Se ela ainda não aconteceu, **pergunte antes de
   começar**: a 20 muda o endereço que os tablets usam.

Depois da 20, todo ícone já instalado num iPad precisa ser removido e adicionado
de novo.

- **Ideia não é tarefa.** O que está em
  [proximos-passos.md](especificacoes/historico/proximos-passos.md) não está na
  spec: exige alinhamento com o dono e enunciado antes de virar código.
- **Uma versão só: tudo é `v1.0`** (decisão do dono, 2026-09-18). Menções a `v1.1`
  e `v1.2` no histórico estão certas como história.
- Detalhes da entrega e das instalações:
  [fila-e-entrega.md](especificacoes/historico/fila-e-entrega.md).

### Comandos

```bash
npm run dev          # servidor de desenvolvimento
npm run db:migrate   # cria/aplica migration após mudar o schema (desenvolvimento)
npm run db:deploy    # só aplica migrations pendentes — o que a implantação usa
npm run db:generate  # regenera o Prisma Client (necessário após mudar o schema)
npm run db:seed      # popula pessoas, inventário e administradores
npm run db:seed:producao  # só as contas do painel — o seed da implantação
npm run db:sanear    # prévia da normalização dos cadastros; grava com -- --aplicar
npm run db:demo      # estado fictício para as capturas da wiki (recusa banco real)
npm run db:studio    # inspecionar o banco
npm run lint         # tem que sair em 0
```

A wiki (`docs/`) é MkDocs, ou seja **Python**, e por isso não está no
`package.json`. As ferramentas ficam em `docs-requirements.txt`, com versões
fixadas, e a receita de ambiente está na seção "Documentação" do
[CONTRIBUTING.md](CONTRIBUTING.md). Com o ambiente ativado:

```bash
mkdocs serve            # a wiki com recarga automática
```

**São três portões, e a Action roda os três** (D13), em jobs separados do
workflow de publicação — o deploy só acontece se os três passarem. Rodá-los
aqui é literalmente rodar o CI:

```bash
mkdocs build --strict          # 1. tem que sair em 0
./.tools/vale/vale.exe docs/   # 2. tem que sair em 0
npm run docs:links             # 3. tem que sair em 0
```

O **Vale** confere o vocabulário controlado em todas as páginas (D03) e, nas em
inglês, o **estilo Microsoft completo** (D13). Ele é binário Go, mora em
`.tools/` (fora do Git) e a receita de instalação está na mesma seção do
[CONTRIBUTING.md](CONTRIBUTING.md). O pacote do estilo Microsoft vem do
`./.tools/vale/vale.exe sync`, uma vez, na versão fixada dentro do
[.vale.ini](.vale.ini).

O **lychee** confere links e âncoras (D13), sobre o site construído — não sobre
`docs/`. Ele também mora em `.tools/`, e o `npm run docs:links` constrói e
confere numa linha só. **Ele é o único dos três que pega âncora quebrada:** o
`--strict` classifica isso como `INFO` e sai em 0.

Os **diagramas BPMN** (D04) têm fonte em `docs/processos-fonte/*.bpmn` e SVG
derivado em `docs/assets/diagramas/`. O SVG **nunca** é editado à mão:

```bash
npm run docs:diagramas               # regrava os SVG a partir dos .bpmn
npm run docs:diagramas -- --verificar # confere sem escrever; é o portão do CI
```

O comando precisa do bpmn-js em `.tools/bpmn-js/` (fora do Git, como o Vale) e
do Chrome. Receita na seção "Documentação" do [CONTRIBUTING.md](CONTRIBUTING.md).

### Prisma 7 — leia antes de escrever qualquer query

Este projeto usa **Prisma 7**, que difere do 6 em pontos que quebram código
escrito de memória:

- O client é importado de `@/lib/prisma` (instância única com driver adapter).
  **Nunca** instancie `new PrismaClient()` direto em um componente ou action.
- O client gerado fica em `src/generated/prisma/` — não é `@prisma/client`.
  Tipos vêm de `@/generated/prisma/client`.
- A URL do banco fica em [prisma.config.ts](prisma.config.ts), **não** no
  `schema.prisma`.
- SQLite exige o driver adapter `@prisma/adapter-better-sqlite3`.
- Após mudar o schema: `npm run db:migrate` **e** `npm run db:generate`. O v7 não
  gera o client automaticamente.
- O caminho relativo em `DATABASE_URL` resolve a partir da **raiz do projeto**
  (CLI e app usam o mesmo `./dev.db`).

A documentação canônica desta versão está instalada em `.agents/skills/prisma-*`.
Leia o guia do seu caso antes de configurar — vale mais que memória de treino.

O mesmo vale para o Next 16: os guias estão em `node_modules/next/dist/docs/`.

### Convenções do projeto

- **Schema**: os nomes de campo seguem a spec, em snake_case (`pessoa_id`,
  `equip_id`, `data_retirada`, `categoria_id`). Não "corrija" para camelCase —
  o enunciado da Tarefa 6 pedia `categoriaId`, e a convenção do projeto venceu
  por decisão explícita. (`pessoa_id` chamava-se `usuario_id` até a Tarefa 10.)
- **`Pessoa.perfil` vale `"Estudante"` ou `"Professor"`** — Title Case, não
  caixa alta (Tarefa 8.1). É o único campo do banco gravado **na forma
  exibida**, e por isso a tela não tem `de-para` de perfil: quem escreve o
  rótulo é `rotuloDePerfil`. Os status continuam em caixa alta; a assimetria é
  intencional, porque nenhum status é exibido cru.
- **Nome e cursos também têm forma canônica** (Tarefa 8.1): nome em Title Case
  com partícula minúscula, cursos na ordem hierárquica SI → CC → EC e o resto
  em ordem alfabética depois. Quem garante isso é
  [sanitizacao.ts](src/lib/sanitizacao.ts), na **escrita** — nunca na leitura.
  Não normalize de novo ao exibir: o banco já está certo, e uma segunda passada
  é a chance de duas telas discordarem.
- **A entidade de quem retira equipamento é `Pessoa`, não `Usuario`** (Tarefa
  10). "Usuário" agora quer dizer **login de administrador**, e só isso: é o
  campo `Administrador.usuario`. Se você encontrar "usuário" em algum lugar
  falando de aluno ou professor, é resíduo — corrija.
- **Matrícula é `String`**, sempre. Converter para número apaga zeros à esquerda.
- **Imagens**: componentes usam import estático de `src/assets/<finalidade>/`;
  `public/` só para URL fixa (favicon, ícones PWA). Detalhes na seção "Imagens e
  assets" do [README.md](README.md).
- **Rotas que leem o banco** precisam ser dinâmicas — sem isso o Next congela os
  dados no build. Confira a classificação das rotas no relatório do `build`.
- Textos de interface em português, voltados a estudante e secretário.

### Commits e sincronização

**Este projeto commita direto na `main`. Não crie branch, não abra PR.** O
histórico é linear desde o primeiro commit, o repositório tem um único autor e
não há revisão de pares — um branch aqui só deixaria trabalho pronto esperando
uma etapa que ninguém vai executar. Isto vale por decisão explícita do dono do
repositório (2026-08-20), e substitui qualquer regra padrão em contrário.

**O ciclo normal de uma tarefa é: implementar, verificar, organizar os commits
na `main` e parar aí.** Quem testa é o dono do repositório, e quem sincroniza
com o remoto é ele, pelo `pull` do lado dele. Deixe os commits prontos e diga
que estão prontos — **não faça `push` por conta própria**. Publicar antes do
teste tira dele a chance de mandar corrigir algo enquanto o histórico ainda é
local.

**A exceção é ele pedir.** Quando a mensagem disser para sincronizar, publicar
ou "dar o pull", aí sim o `push` faz parte da tarefa. Autorização em uma tarefa
não vale para a seguinte.

Sobre a forma das mensagens: `tipo(escopo): assunto`, **sem acento**, corpo
explicando o **porquê** (a alternativa descartada, a medição, o conflito que
apareceu), e o rodapé `Co-Authored-By:`. Corte por tema, não por arquivo nem por
sessão — o enunciado da tarefa entra antes da implementação, e correção de
defeito antigo vai em commit próprio. Leia os últimos commits antes de escrever
o primeiro.

### Regra de negócio que não é óbvia pelo código

O status `AGUARDANDO_BAIXA` separa "o usuário disse que devolveu" de "o secretário
recolheu". Enquanto o empréstimo está nesse estado, o equipamento **não** volta
para `DISPONIVEL` — só a confirmação no `/admin` fecha o ciclo. Quebrar isso faz o
sistema oferecer no tablet um equipamento que ainda está na bancada.

Cada item emprestado gera um registro **separado** em `Emprestimo`.

**São três marcadores temporais, e cada um tem um dono só** (Tarefa 12):
`data_retirada` é o tablet entregando, `data_devolucao` é o tablet **declarando**
a devolução (`ATIVO` -> `AGUARDANDO_BAIXA`) e `data_baixa` é o secretário
**conferindo fisicamente** (`AGUARDANDO_BAIXA` -> `CONCLUIDO`). A diferença entre
os dois últimos é o tempo de prateleira — o aparelho parado na bancada, invisível
para o tablet e para o inventário. Até a Tarefa 12 a baixa **sobrescrevia** a
`data_devolucao`, então esse intervalo dava zero sempre; se alguém devolver aquela
linha ao `updateMany` de `darBaixa`, a métrica volta a mentir sem nenhum erro
aparecer.

`INATIVO` é a aposentadoria do equipamento, e existe porque **equipamento não é
apagado**: `Emprestimo.equip_id` aponta para ele, e um DELETE levaria junto o
histórico do semestre passado. O item inativo some do tablet (nem nas contagens
entra) e continua na lista do inventário, em cinza, com botão de reativar.
Categoria, ao contrário, pode ser apagada de verdade — nenhum `Emprestimo`
aponta para ela —, mas só quando está vazia, e quem recusa é o banco.

**`Pessoa.status` tem o mesmo nome e uma regra diferente do `Equipamento`.**
Pessoa também nunca é apagada (`Emprestimo.pessoa_id` aponta para ela, e o
banco recusa o DELETE com P2003), mas o `INATIVO` dela é **assimétrico**:
bloqueia a **retirada** e libera a **devolução**. Quem foi inativado costuma
estar com um aparelho na mochila, e travar os dois lados faria a inativação
garantir que o equipamento nunca volta. Por isso a matrícula inativa entra no
tablet normalmente — a grade de categorias é que dá lugar a uma explicação. Pelo
mesmo motivo, inativar alguém com empréstimo aberto é **permitido** (com aviso),
ao contrário do equipamento, cuja situação trava até o ciclo fechar.

**Toda mudança de situação feita no painel grava uma linha em
`MudancaDeStatus`** (Tarefa 17): `de`, `para`, `em`, `administrador_id` e o
**retrato** `administrador_nome`. Só as transições do painel
(`DISPONIVEL` ↔ `MANUTENCAO` ↔ `INATIVO`) — o `EMPRESTADO` não entra, porque
retirada e baixa já moram em `Emprestimo`, e o seed e o `db:demo` escrevem
`Equipamento.status` sem passar por ali. A linha nasce **na mesma transação**
do `updateMany`, e só quando ele contou 1: histórico é de mudança que
aconteceu. A FK do administrador é nula com `SetNull` porque a recuperação de
senha documentada é apagar a conta e ressemear — e o nome fica gravado ao
lado para o "quem" não virar "—". **Não há linha de abertura para quem já
estava em manutenção na instalação**: o relatório mostra "desde —" e conta
zero dias, de propósito. O relatório monta as **estadias** (entrada até a
saída seguinte do mesmo aparelho) e aplica duas regras de período escritas no
tipo `RelatorioDeManutencao`: evento (a entrada conta no período em que `em`
cai) e tempo (a fatia da estadia dentro do período, recortada em hoje). Quem
"unificar" as duas faz um mês inteiro parado valer zero.

A matrícula é editável no painel, e a correção dela **leva o histórico junto**
(`onUpdate: Cascade` + `PRAGMA foreign_keys = 1`). Só aceita dígitos, até 15,
porque é isso que o teclado do tablet consegue digitar.

**A `Avaliacao` é anônima por construção, e a construção tem três peças que
parecem arbitrárias** (Tarefa 14): a linha guarda **só nota e dia** (sem
matrícula, perfil nem hora — carimbo com segundos cruzaria com
`Emprestimo.data_retirada`); o **id é sorteado**, não autoincremento (a ordem
de gravação no dia é a ordem das retiradas das pessoas perguntadas naquele
dia — sequencial, ele seria o carimbo de volta); e o **CSV sai ordenado por
`dia, nota`**, nunca por id. Quem "otimizar" qualquer uma das três recria o
pareamento sem nenhum erro aparecer. A regra dos 30 dias mora em
`Pessoa.avaliacao_pedida_em`, gravada quando os rostos **aparecem** — não quando
alguém responde —, e é isso que faz "pedida" contar quem ignorou (a taxa de
resposta é a métrica que denuncia fadiga). A linha nasce com `nota` nula na
mesma transação da retirada; o toque a preenche uma vez só (`updateMany` com
`nota: null`).

### Decisões de design que não se refazem sem motivo

O porquê de cada uma está nas Tarefas [3](especificacoes/historico/tarefa-03.md),
[4](especificacoes/historico/tarefa-04.md) e [5](especificacoes/historico/tarefa-05.md).

- **Existem dois verdes.** O da logo (`#3aaa35`) serve para borda, ícone grande e
  realce, **nunca** para texto ou fundo de botão; para isso existe
  `marca-verde-forte`. Os tokens vivem em `@theme` no
  [globals.css](src/app/globals.css).
- Tema claro, sem variante escura. Alvo de toque mínimo de 64px. A medida de
  referência do tablet deitado é 1280x800.
- Variante de tamanho é propriedade do componente, não classe por cima: no
  Tailwind 4, utilidades concorrentes se resolvem pela ordem no CSS gerado.
- Modal é `<dialog>` nativo com `showModal()`.
- **Escrita sempre filtra pela matrícula**, nunca só pelo id que veio da tela:
  Server Action é endpoint POST público.
- **O status de origem é derivado do destino**, nunca recebido da tela, e
  `EMPRESTADO` não é um botão no inventário.
- Datas são formatadas no servidor e descem como texto pronto.

### Histórico: o que ler antes de mexer

Procure primeiro com `git grep <termo> especificacoes/historico` e abra só o
arquivo que interessa.

| Vai mexer em | Leia |
| --- | --- |
| Retirada, devolução, tela do tablet | `tarefa-02`, `tarefa-03`, `tarefa-05`, `tarefa-19` |
| Painel e baixa física | `tarefa-04`, `tarefa-12` |
| Inventário, categorias, busca | `tarefa-06`, `tarefa-07`, `tarefa-17`, `correcoes-fora-de-tarefa` |
| Pessoas, importação, planilha modelo | `tarefa-08`, `tarefa-8-1`, `tarefa-09` |
| Login, sessão, contas do painel | `tarefa-10`, `tarefa-11` |
| Relatórios e exportação | `tarefa-13`, `tarefa-16`, `tarefa-17` |
| Avaliação anônima | `tarefa-14` |
| Créditos do desenvolvedor | `tarefa-15` |
| Instalação, atualização, backup, serviço | `tarefa-18`, `fila-e-entrega`, `ambiente` |
| Wiki: estrutura, estilo, CI | `tarefa-d01` a `tarefa-d04`, `tarefa-d13`, `ambiente` |
| Wiki: páginas de processo | `tarefa-d05` a `tarefa-d09` |
| Wiki: referência, home, inglês, estudo de caso | `tarefa-d10` a `tarefa-d12`, `tarefa-d14` |

**Ao fechar uma tarefa, registre em `especificacoes/historico/tarefa-NN.md`, e não
aqui.** Este arquivo entra inteiro no contexto de toda sessão: só recebe regra que
vale para qualquer tarefa. Atualize a fila acima e, se preciso, a tabela.

### Ambiente

O detalhe e as medições estão em [ambiente.md](especificacoes/historico/ambiente.md).

- O `.env` só tem `DATABASE_URL`. As contas do painel nascem no `npm run db:seed`
  com a senha `Mudar@123`: **trocar antes de usar no balcão**.
- **Não rode `npm audit fix --force`**: ele rebaixa o Prisma para 6.x.
- **Não troque a origem do `xlsx`** (CDN da SheetJS): a do npm é vulnerável.
- `better-sqlite3` fica na mesma faixa do adapter. Um clone limpo precisa de acesso
  ao github.com no `npm ci`.
- `bcryptjs`, não `bcrypt`, e sem `@types/bcryptjs`.
- `recharts` e `react-is` têm versão exata, e o Recharts só entra por
  `next/dynamic` com `ssr: false`.
- **Antes de encerrar algo na porta 3000, rode `Get-Service Emprestimos`.** Se o
  serviço existe, aquela porta é a produção: não o encerre. Suba servidor de
  verificação em 3100+.
- Vale, lychee e bpmn-js moram em `.tools/`, fora do Git. As versões do Vale e do
  lychee aparecem no CONTRIBUTING e no workflow: ao subir uma, suba nos dois.
- Ao subir o `mkdocs-material`, confira a versão do Mermaid fixada no `mkdocs.yml`.
- O ESLint não lê o `.gitignore`: diretório gerado novo entra em `globalIgnores`.
- `prisma/data/usuarios.csv` (planilha real, dados pessoais) está no `.gitignore`.
  Versione apenas `usuarios.example.csv`.
