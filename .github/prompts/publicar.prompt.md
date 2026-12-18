---
name: publicar
description: Publica no Doxa Report o relatório final desta conversa.
agent: agent
---

Leia `.github/skills/newsletter/SKILL.md` e siga o fluxo editorial de publicação.

Use a versão final do relatório aprovado nesta conversa. Se não houver um título claro, pergunte antes de publicar. Crie uma pasta `_posts/<slug>/` com o Markdown e os assets do relatório. Não crie cópias ou links simbólicos do Markdown na raiz de `_posts/`. Para publicar cada mídia, mantenha o arquivo na pasta do relatório e crie um link simbólico em `assets/`. Valide que o relatório aparece uma única vez e publique as alterações no repositório. Use a marca Doxa Report e escolha uma categoria apropriada entre `Política`, `Tecnologia` e `Análise`. Não salve a conversa em `conversation-logs/` como parte desta ação. Ao terminar, informe o título e a URL publicada; só afirme que publicou depois de confirmar o deploy.
