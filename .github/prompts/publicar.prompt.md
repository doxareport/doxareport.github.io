---
name: publicar
description: Publica no Doxa Report o relatório final desta conversa.
agent: agent
---

Leia `.github/skills/newsletter/SKILL.md` e siga o fluxo editorial de publicação.

Use a versão final do relatório validada nesta conversa. Antes de criar branch ou PR, pergunte no chat: “Quem vai aprovar o pull request: você ou eu?” Aguarde a resposta e siga o processo integral no skill, sem mesclar antes da aprovação.

Cada relatório deve ficar em `_posts/<slug>/AAAA-MM-DD-titulo-em-kebab-case.md`, com os arquivos de mídia na subpasta `assets/`. Para cada mídia referenciada, crie um link simbólico em `assets/` na raiz do repositório apontando para o arquivo original dentro da pasta do relatório, com `<slug>-<nome-do-arquivo>` para evitar colisões; use esse caminho público no Markdown. Não crie cópia nem link simbólico do Markdown na raiz de `_posts/`. Valide que o relatório aparece uma única vez e que layout, painel opcional “Pilares” e imagens atendem ao skill. Não salve a conversa em `conversation-logs/` como parte desta ação. Informe o título, o PR e, só após confirmar o deploy, a URL publicada.
