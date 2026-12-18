# Instruções do repositório

## Publicar um relatório

Use `/publicar` no Copilot Chat com este repositório aberto. Para cada relatório, o fluxo pergunta quem aprovará o PR (você ou o assistente), cria uma branch e abre um pull request. O PR não pode ser mesclado antes da aprovação. Se o assistente não puder registrar a aprovação no GitHub por limitação de permissão, a aprovação fica aguardando você.

Crie uma pasta por relatório em `_posts/<slug>/`, com o arquivo `AAAA-MM-DD-titulo-em-kebab-case.md` e uma subpasta `assets/` para os arquivos da publicação. Use o layout `post`, título, data, categoria (`Política`, `Tecnologia` ou `Análise`) e resumo no front matter. O Jekyll descobre o post na pasta e atualiza automaticamente a lista da página inicial e o feed Atom. Não crie cópias ou links simbólicos do Markdown na raiz de `_posts/`.

Para cada mídia referenciada pelo site, crie um link simbólico em `assets/` na raiz apontando para o arquivo guardado na pasta do relatório. Use `<slug>-<nome-do-arquivo>` no link e no caminho público do Markdown, por exemplo `/assets/meu-relatorio-grafico.png`, para evitar colisões. O arquivo original continua junto ao relatório; o link simbólico o disponibiliza pelo caminho que o Jekyll publica.

Exemplo, executado na raiz do repositório:

```sh
ln -s "../_posts/meu-relatorio/assets/grafico.png" "assets/meu-relatorio-grafico.png"
```

O corpo do relatório é justificado. Imagens devem ter texto alternativo, ocupar 80% da largura do texto e ficar centralizadas.

Para mostrar um painel lateral “Pilares”, adicione ao front matter uma lista opcional de frases curtas:

```yaml
---
layout: post
title: "Título do relatório"
date: 2026-12-18
categories: [Análise]
excerpt: "Resumo curto do relatório."
pillars:
  - "O poder se concentra onde os dados se acumulam."
  - "Infraestrutura também é influência."
---
```

Sem esse campo, o painel não aparece. Consulte `.github/skills/newsletter/SKILL.md` para o fluxo completo e `.github/prompts/publicar.prompt.md` para o comando.

## Registrar conversas

Use `/salvar-conversa` para registrar um diálogo encerrado. Os logs devem ser arquivos Markdown (`.md`) em `conversation-logs/`, com um ID para retomada. Os registros são visíveis no repositório, mas excluídos do site.

## Desenvolvimento local

O site usa Jekyll e pode ser executado com `bundle exec jekyll serve` em um ambiente com as dependências do GitHub Pages.

## Arquivos internos

Os registros de conversa, este arquivo e as instruções em `.github/` pertencem ao repositório, não ao site. A configuração Jekyll os exclui do conteúdo publicado.
