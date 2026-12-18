# Doxa Report

Newsletter editorial **Doxa Report** sobre política, tecnologia e disputas de poder. Seu slogan é “Opinião sintética sobre o poder.” O conteúdo é produzido com GPT; o site é gerado com GitHub Pages e Jekyll.

## Publicar um relatório

Adicione um arquivo Markdown em `_posts/` com o formato `AAAA-MM-DD-titulo-em-kebab-case.md`. Use o layout `post`, título, data, categoria (`Política`, `Tecnologia` ou `Análise`) e resumo no front matter. A lista da página inicial e o feed Atom são atualizados automaticamente.

No Copilot Chat com este repositório aberto, use `/publicar` quando o texto estiver pronto para publicar. O prompt fica em `.github/prompts/publicar.prompt.md`; consulte `.github/skills/newsletter/SKILL.md` para as regras editoriais e de registro de conversas. A marca correta é **Doxa Report**, não “Dox Report”.

## Arquivos internos

Os registros de conversa são salvos em Markdown (`.md`) em `conversation-logs/`. Esses registros e as instruções em `.github/` pertencem ao repositório, não ao site. A configuração Jekyll os exclui do conteúdo publicado.

## Desenvolvimento local

O site usa Jekyll e pode ser executado com `bundle exec jekyll serve` em um ambiente com as dependências do GitHub Pages.
