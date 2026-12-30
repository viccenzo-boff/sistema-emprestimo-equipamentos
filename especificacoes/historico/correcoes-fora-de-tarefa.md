# Correções fora de tarefa (2026-09-14)

> Histórico, movido do `AGENTS.md` em 2026-12-30 sem mudar o texto (só os links relativos). "Acima", "abaixo" e "este arquivo" referem-se ao `AGENTS.md` daquela época.

**Correções fora de tarefa (2026-09-14):** o detalhe da recusa ao excluir
categoria em uso (`AJUDA_DA_CATEGORIA_EM_USO`, em
[actions.ts](../../src/app/admin/actions.ts)) mandava inativar os equipamentos como se
isso liberasse a exclusão — não libera, medido na D08. A frase agora diz o que
acontece: categoria com equipamento não pode ser excluída, e inativar os
aparelhos dela a tira da grade do tablet (`listarCategorias` não conta `INATIVO`
e descarta categoria com total zero). A recusa foi provocada de novo pela
corrida da D08 (categoria vazia no render, equipamento inserido por fora, clique
na tela velha), a mensagem lida na linha foi conferida contra a constante
**extraída do código**, e a captura `12-recusa-ao-apagar-categoria.png` foi
refeita — mesmo enquadramento, 1022px de largura, agora com 247px de altura
porque o detalhe tem quatro linhas. Não há mais defeito de produto conhecido em
aberto.
