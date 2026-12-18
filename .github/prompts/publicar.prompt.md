---
name: publicar
description: Publica no Doxa Report o relatório final desta conversa.
agent: agent
---

Leia `.github/skills/newsletter/SKILL.md` e siga o fluxo editorial de publicação.

Use a versão final do relatório validada nesta conversa. Antes de criar branch ou PR, pergunte no chat: “Quem vai aprovar o pull request: você ou eu?” Aguarde a resposta e siga o processo integral no skill, sem mesclar antes da aprovação.

Cada publicação deve ficar em `_posts/AAAA-MM-DD-slug/`, com o Markdown `AAAA-MM-DD-slug.md` e os recursos em `assets/`. Valide que corpo e imagens seguem o estilo previsto, que o painel lateral “Pilares” só aparece quando houver `pillars` no front matter, e que o workflow copia os assets para o site. Não salve a conversa em `conversation-logs/` como parte desta ação. Informe o título, o PR e, só após confirmar o deploy, a URL publicada.
