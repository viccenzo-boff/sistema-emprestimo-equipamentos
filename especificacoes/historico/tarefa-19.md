# Tarefa 19 — Tela cheia no tablet

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Tarefa 19 — Tela cheia no tablet (concluída, menos o degrau do iPad):**
o portal passa a abrir **sem barra de endereço** quando aberto pelo ícone da
tela de início de um iPad —
[tarefa-19-tela-cheia-no-tablet.md](../../especificacoes/tarefas/concluidas/tarefa-19-tela-cheia-no-tablet.md).
Entrega as tags de web app no `metadata` do [layout](../../src/app/layout.tsx), o
[manifest.ts](../../src/app/manifest.ts) (rota `/manifest.webmanifest`, estática),
os três ícones em `public/` gerados por
[scripts/gerar-icones.mjs](../../scripts/gerar-icones.mjs), e a seção **Requisitos
do tablet** mais os Passos 5 e 6 reescritos em
[Instalar no Windows 11](../../docs/instalacao/windows-11.md). **Nenhuma tela do
portal ou do painel mudou** — e isso foi afirmado, não suposto (ver a última
decisão). **Sem dependência nova** e sem migration: o `sharp` que gera os
ícones é dependência do próprio Next e só roda no script.

`tsc`, `lint` e `build` em 0, com a `/` e o `/manifest.webmanifest`
**estáticos** (`○`) e as seis rotas do painel dinâmicas (`ƒ`);
`mkdocs build --strict`, `vale docs/` (34 arquivos, 0 erro) e
`npm run docs:links` (38 páginas, 3277 referências) em 0. Verificação em
quatro degraus, com o `dev.db` do dono **conferido por md5** no fim
(`fc22b0b856d7da6b0a704e861939190b`, idêntico — nunca foi tocado): as
medidas da logo por `sharp` contra o arquivo real; o gerador rodado duas
vezes com comparação byte a byte; HTTP real contra o `next start` na porta
3102 (36 asserções — as duas tags de web app, o manifest e os três PNG com
as dimensões lidas **dos bytes** do IHDR, não do nome do arquivo); e
navegador real por CDP nas duas orientações do tablet (14).

**O que NÃO foi visto acontecer:** o degrau do iPad. O aparelho é do dono e
ele ainda não testou. Falta conferir lá: a página abre **com estilo**;
"Adicionar à Tela de Início" cria o ícone com o nome **Empréstimos**;
aberto pelo ícone, **não há barra de endereço**; a retirada inteira funciona
(teclado, categorias, confirmação, QR); volta à matrícula em 2 min; o Acesso
Guiado prende a tela. **Anote a versão do iPadOS** — há relato de que o
iPadOS 26 abre como web app *qualquer* site adicionado à tela de início, e
nesse caso o teste **não prova** que as tags funcionam; o degrau só fecha num
aparelho entre 16.4 e 25.

**Decisões da Tarefa 19** (não refazer sem motivo):

- **`src/app/icon.png` NÃO entrou, contra a letra do enunciado — e a razão
  foi medida.** Ele o pedia como "favicon, convenção do Next", mas o projeto
  já tem `src/app/favicon.ico`, e **com o `.ico` presente o Next emite um só
  `<link rel="icon">`, apontando para ele** (`sizes="256x256"`). O
  `icon.png` virava uma rota estática (`/icon.png`, 200, `image/png`) que
  **nenhuma página referenciava** — e nada acusaria: o build passa, o
  arquivo existe, o ícone do navegador continua certo porque vem do `.ico`.
  Conferido por HTTP contra o `next start`, lendo as tags do HTML da `/`.
  O comentário em `ALVOS`, dentro do gerador, diz onde ele volta se o
  `favicon.ico` sair um dia.
- **A tag da Apple é escrita à mão em `other`, e as duas convivem de
  propósito.** Para `appleWebApp`, o Next 16 emite
  `<meta name="mobile-web-app-capable">` — o nome padronizado — e **não**
  `apple-mobile-web-app-capable`, que é o que o iPadOS 16.4 a 17.3 entende.
  Sem a segunda, "Adicionar à Tela de Início" naquela faixa abre **com** a
  barra do Safari e a tarefa parece feita. As duas foram afirmadas no HTML
  servido **e** no DOM montado. Não remova nenhuma.
- **Os ícones são gerados por script versionado, não feitos à mão**, e o
  gerador é **determinístico**: rodado duas vezes, sai byte a byte igual
  (`--verificar` compara por SHA-256 e sai em 1 se divergir). Sem isso, um
  portão de comparação reprovaria arquivo recém-gerado — a armadilha que os
  SVG dos diagramas já tinham dado na D04.
- **O recorte é por LINHA, nunca por coluna, e a caixa do símbolo é
  calculada — não cravada.** A logo é empilhada, com uma faixa horizontal
  inteiramente vazia em `y=233..263` (31px); o maior vão vertical vazio do
  arquivo inteiro tem **5px**, então não existe corte limpo entre símbolo e
  palavra no eixo horizontal. O script corta `y=0..232` e acha a caixa
  envolvente sozinho. **Refaça a medição se a logo for trocada** — é o único
  número cravado no script.
- **Dois números da §3 do enunciado estavam errados, e não mudam a
  receita.** Ela diz que o símbolo ocupa "~181 colunas" e a palavra "295":
  medido sob cinco limiares diferentes de alfa, todos concordando, o símbolo
  é **x=105..340 (236 colunas) × 233 linhas** e a palavra ocupa a largura
  inteira (444). Como o gerador calcula a caixa, os dois eram contexto, não
  entrada. Os números **decisivos** conferiram exatos: 444×351, a faixa
  vazia, o vão de 5px e o corte em `y=232`.
- **A ampliação do ícone de 512 é 1,76×, e não os 2,2× que o enunciado
  aceitou.** O 2,2 é `512/232`, sem a margem; com os 10% de cada lado o
  conteúdo tem 409,6px. A decisão do dono (aceitar ampliar) vale com folga
  maior do que a que ele aprovou. Os dois que aparecem na tela saem por
  **redução**: 0,62× no de 180 e 0,66× no de 192.
- **Branco OPACO no fundo, e não transparência.** O iOS compõe o
  `apple-touch-icon` sobre **preto** — um PNG com alfa sairia com halo
  escuro em volta do símbolo. Vale para os três, porque o mesmo arquivo pode
  acabar em qualquer um dos dois sistemas.
- **A reserva de DHCP virou Passo 5, com o tablet empurrado para Passo 6.**
  Ela era conselho no fim do Passo 5 ("Dois cuidados que não têm a ver com o
  sistema") e agora é passo obrigatório **antes** de instalar o ícone: o
  ícone da tela de início grava o endereço do dia, e se o roteador trocar o
  IP ele para de abrir — semanas depois, sem o tablet dizer o motivo. A
  renumeração levou junto a linha da tabela "Se der errado" que apontava
  para o Passo 5, que agora aponta para a âncora certa **e** manda remover e
  readicionar o ícone, que a reserva sozinha não conserta.
- **O guia não cita número de tarefa.** Quem o lê é a coordenação: a
  consequência da futura Tarefa 20 está escrita como "se o endereço do
  sistema mudar um dia", e a ausência do "Instalar aplicativo" no Android
  como "o Chrome só instala páginas servidas por `https://`" — sem mandar
  ninguém procurar um enunciado.
- **As âncoras geradas são ASCII e o markdownlint do editor acusa errado** —
  ele esperava `#passo-5-fixar-o-endereço-…` com acento. Conferido no HTML
  **gerado**: o Python-Markdown escreve
  `id="passo-5-fixar-o-endereco-do-computador-no-roteador"`. Mesma armadilha
  já registrada na D03; não "corrija" para a forma acentuada.
- **A promessa "nenhuma tela do portal muda" foi afirmada, e não suposta.**
  `viewport-fit=cover` é mudança de renderização: o roteiro de navegador
  mediu as duas orientações do tablet (1280x800 e 800x1280) e afirmou tela
  renderizada com a folha de estilo aplicada, **sem rolagem horizontal**
  (documento igual à janela nas duas) e os 13 botões do teclado no lugar.
  **O que ele não cobre é o iPad Pro:** `viewport-fit=cover` estende o
  conteúdo até as bordas arredondadas, e a `BarraSelecao` é fixa no rodapé —
  se o teste do dono for num iPad Pro, **olhe se o botão de confirmar
  encosta no indicador de início**. Num iPad sem bordas arredondadas não há
  o que ver.
- **Esperar o texto do `h1` não prova que a folha de estilo aplicou.** A
  asserção de fonte reprovou **só na primeira** orientação e passou na
  segunda — duas asserções vizinhas se contradizendo, que é sintoma de
  roteiro e não de produto. A condição de "pronto" passou a incluir o CSS
  ter aplicado; sem isso, mede-se a primeira pintura.
- **A verificação nunca tocou a porta 3000.** Ela estava com um processo
  `node` do dono (pid 6728); o `next start` da sessão subiu na **3102** e foi
  encerrado **por PID**, nunca por nome de imagem. O `dev.db` tem o mesmo md5
  do começo da sessão.
