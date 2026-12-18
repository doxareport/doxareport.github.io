# Doxa Report

Newsletter de crônicas e histórias para ler sem pressa. O site é gerado com GitHub Pages e Jekyll.

## Publicar uma crônica

Adicione um arquivo Markdown em `_posts/` com o formato `AAAA-MM-DD-titulo-em-kebab-case.md`. Use o layout `post`, o título, a data, a categoria `Crônica` e um resumo no front matter. A lista da página inicial e o feed Atom são atualizados automaticamente.

No Copilot Chat com este repositório aberto, use `/publicar` quando o texto estiver pronto para publicar. O prompt fica em `.github/prompts/publicar.prompt.md`; consulte `.github/skills/newsletter/SKILL.md` para as regras editoriais e de registro de conversas.

## Arquivos internos

Os registros em `conversation-logs/` e as instruções em `.github/` pertencem ao repositório, não ao site. A configuração Jekyll os exclui do conteúdo publicado.

## Desenvolvimento local

O site usa Jekyll e pode ser executado com `bundle exec jekyll serve` em um ambiente com as dependências do GitHub Pages.
