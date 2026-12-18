# Instruções do repositório

## Publicar um relatório

Use `/publicar` no Copilot Chat com este repositório aberto. Para cada relatório, o fluxo pergunta quem aprovará o PR (você ou o assistente), cria uma branch e abre um pull request. O PR não pode ser mesclado antes da aprovação. Se o assistente não puder registrar a aprovação no GitHub por limitação de permissão, a aprovação fica aguardando você.

Cada relatório fica numa pasta própria em `_posts/AAAA-MM-DD-slug/`, com o arquivo `AAAA-MM-DD-slug.md` e os recursos em `assets/`. O arquivo Markdown usa `layout: post`, título, data, categoria (`Política`, `Tecnologia` ou `Análise`) e resumo no front matter. A página inicial e o feed Atom são atualizados automaticamente.

O corpo do relatório é justificado. Imagens devem ter texto alternativo, ocupar 80% da largura do texto e ficar centralizadas. Referencie imagens com caminho relativo, como `assets/grafico.png`; o workflow de Pages copia os assets para a página do relatório.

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
