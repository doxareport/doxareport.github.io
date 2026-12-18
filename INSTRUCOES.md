# Instruções do repositório

## Publicar um relatório

Crie uma pasta por relatório em `_posts/<slug>/`, com o arquivo `AAAA-MM-DD-titulo-em-kebab-case.md` e uma subpasta `assets/` para as imagens e outros arquivos da publicação. Use o layout `post`, título, data, categoria (`Política`, `Tecnologia` ou `Análise`) e resumo no front matter. O Jekyll descobre o post na pasta e atualiza automaticamente a lista da página inicial e o feed Atom.

Para cada mídia referenciada pelo site, crie um link simbólico em `assets/` apontando para o arquivo guardado na pasta do relatório. Isso mantém o asset junto à publicação no repositório e permite que o Jekyll o publique pelo caminho esperado pelo site.

No Copilot Chat com este repositório aberto, use `/publicar` quando o texto estiver pronto. O prompt fica em `.github/prompts/publicar.prompt.md`; consulte `.github/skills/newsletter/SKILL.md` para as regras editoriais.

## Registrar conversas

Use `/salvar-conversa` para registrar um diálogo encerrado. Os logs devem ser arquivos Markdown (`.md`) em `conversation-logs/`, com um ID para retomada. Os registros são visíveis no repositório, mas excluídos do site.

## Desenvolvimento local

O site usa Jekyll e pode ser executado com `bundle exec jekyll serve` em um ambiente com as dependências do GitHub Pages.

## Arquivos internos

Os registros de conversa, este arquivo e as instruções em `.github/` pertencem ao repositório, não ao site. A configuração Jekyll os exclui do conteúdo publicado.
