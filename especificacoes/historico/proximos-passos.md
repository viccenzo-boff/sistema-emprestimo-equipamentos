# Próximos passos possíveis

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Próximos passos possíveis:** ~~PWA do tablet~~ (virou a Tarefa 19, **feita**
em 2026-09-22 — o que sobra dela é o install do Chrome no Android, que
depende do HTTPS da Tarefa 20, e um service worker, que continua
deliberadamente **fora** de escopo: sem o PC não há o que fazer offline, e
cache velho é a fonte clássica de "atualizei e o tablet mostra o antigo"),
histórico de empréstimos concluídos no painel, e — agora que existe
conta individual — registrar **quem** deu baixa em cada empréstimo (a Tarefa 10
criou a identidade, a 11 deu a cada pessoa uma senha própria, a 12 passou a
registrar **quando** a baixa aconteceu — e o **quem** continua não existindo,
porque `Emprestimo` não tem coluna de administrador).

Os quatro relatórios declarados existem desde a Tarefa 17: ocupação,
satisfação, o Ranking de Consumo e o Índice de Manutenção, com período e
exportação em `.xlsx`. O que continua fora: a comparação com o período
anterior (delta, seta de tendência), picos por hora do dia ou por dia da
semana, filtro por categoria, pessoa ou perfil dentro do relatório (§9 da
Tarefa 16), o motivo ou observação da manutenção (campo de texto ao mudar a
situação) e "em manutenção desde" no selo do inventário (§8 da Tarefa 17). A
aba **Satisfação** continua exportando a lista crua em CSV; o Excel em
português a abre numa coluna só ao clicar duas vezes, e a troca de separador
para `;` é uma linha, se um dia incomodar. Subir o Next para a 16.3.5 é
sessão própria, curta, com `build` e navegador refeitos. Nada disso está na
spec — confirmar antes de construir.
