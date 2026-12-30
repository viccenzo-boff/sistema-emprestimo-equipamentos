# Tarefa 3 — Fluxo 2

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Tarefa 3 — Fluxo 2 (concluída):** devolução pelo usuário, na mesma rota `/`.
A tela seguinte à matrícula virou `TelaInicio`, que reúne "Meus equipamentos"
(empréstimos `ATIVO` da matrícula) e a grade de categorias. `tsc`, `lint` e
`build` em 0; as actions foram exercitadas contra o `dev.db` e também pela via
HTTP real (POST com `Next-Action`), confirmando que o `Equipamento` **não** muda
de status na devolução.

**Decisões de design já tomadas** (não refazer sem motivo):

- Paleta extraída da logo por leitura dos pixels: azul `#023770`, verde
  `#3aaa35`. Os tokens vivem em `@theme` no [globals.css](../../src/app/globals.css).
- **Existem dois verdes.** O verde da logo dá 3,0:1 sobre branco — serve para
  borda, ícone grande e realce de seleção, **nunca** para texto ou fundo de
  botão. Para isso existe `marca-verde-forte` (5,4:1). Todos os pares de cor da
  interface foram conferidos com cálculo de contraste, não a olho.
- Tema claro, sem variante escura: o tablet fica sob luz forte e tela escura
  vira espelho. `color-scheme` está fixado em `light`.
- Tipografia: Geist Sans para tudo; a monoespaçada só nas etiquetas
  (`NOTE-01`), que precisam bater caractere a caractere com o adesivo do
  aparelho — por isso a etiqueta aparece inteira na tela, nunca "embelezada".
- Alvo de toque mínimo de 64px (`min-h-16` no [Botao](../../src/components/ui/Botao.tsx)).
  Variantes de tamanho são propriedades do componente, não classes soltas: no
  Tailwind 4 duas utilidades concorrentes se resolvem pela ordem no CSS gerado,
  então "sobrescrever" por `className` sai aleatório (e o `!` de importante virou
  sufixo: `px-0!`, não `!px-0`). A mesma armadilha vale para recuo: por isso o
  campo do painel é composto a partir de `CAMPO_SEM_LADOS`, e quem precisa de
  outro recuo (a lupa da busca à esquerda, a seta do `<select>` à direita) monta
  o seu em vez de somar `pl-12` por cima de um `px-4`.
- **Modal é `<dialog>` nativo com `showModal()`**, não `<div>` posicionada. Dá de
  graça a trava de foco, o `inert` no resto da página e o *top layer* — que
  resolve a briga de `z-index` com a `BarraSelecao`, sticky no rodapé. Efeito
  colateral que já economizou código: enquanto o modal está aberto, spinner ou
  estado "travado" nas linhas atrás dele seriam desenhados onde ninguém vê.
- **"Meus equipamentos" e as categorias dividem a tela em paisagem**, empilhadas
  em retrato — a mesma solução da `TelaMatricula`, pelo mesmo motivo medido.
  Empilhado nos dois casos, **três** empréstimos já empurravam a grade de
  categorias para fora de um tablet deitado (1280x800): quem vinha retirar via
  três caixas de ícone sem rótulo. Isso foi medido no navegador, não estimado.
  A lista fica à esquerda e primeiro no HTML, para ordem visual e ordem de
  leitura coincidirem. Sem nenhum empréstimo ativo a seção some inteira e a tela
  volta a ser a do Fluxo 1, com o mesmo `h1`.
- A legenda da linha diz "Tablet · ontem às 12:26" e esconde "retirado" em
  `sr-only`. Não é enfeite: na coluna estreita sobram 199px e a versão com a
  palavra ocupa 256px, quebrando em duas linhas. Quem enxerga tem o contexto da
  seção; quem ouve, não — então a palavra continua lá para o leitor de tela.
- **Escrita sempre filtra pela matrícula**, nunca só pelo id que veio da tela.
  Server Action é endpoint POST público: sem o filtro, um POST direto daria
  baixa no empréstimo de qualquer pessoa chutando um id sequencial.
