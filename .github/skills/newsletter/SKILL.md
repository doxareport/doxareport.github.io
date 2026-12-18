---
name: doxa-newsletter
description: Gerencia as crônicas publicadas, os registros de conversa e o fluxo editorial do Doxa Report.
---

# Fluxo editorial do Doxa Report

Este repositório contém um site GitHub Pages e materiais internos do projeto. Antes de alterar arquivos, confira o estado atual do repositório e preserve qualquer conteúdo existente.

## Publicar uma crônica

Só publique quando a pessoa pedir explicitamente `/publicar`. O texto pode ter sido escrito ao longo da conversa. Use a versão final aprovada, sem inventar trechos nem alterar o sentido ou a voz da pessoa. Se o título não estiver claro, pergunte antes de publicar.

1. Crie `_posts/AAAA-MM-DD-titulo-em-kebab-case.md` com front matter Jekyll: `layout: post`, `title`, `date`, `categories: [Crônica]` e `excerpt`.
2. Inclua o texto completo em Markdown. Não acrescente ao post conteúdo da conversa que não faça parte da crônica.
3. Verifique que o post aparece na lista da página inicial e que os diretórios `conversation-logs/` e `.github/` continuam excluídos da saída do site.
4. Publique as alterações no repositório e confira o resultado da execução do GitHub Pages. Informe a URL da crônica quando estiver disponível; se a publicação falhar, explique o erro sem afirmar que foi publicada.

Se a pessoa não fornecer uma data, use a data atual no fuso `America/Sao_Paulo`. Gere o slug a partir do título, sem acentos e em letras minúsculas.

## Registrar e reabrir conversas

Não salve conversas automaticamente. Só crie ou atualize um registro quando a pessoa disser que a conversa terminou e pedir para salvar o log. Salve a conversa em `conversation-logs/` com um ID curto e estável; inclua o ID e a data no nome do arquivo e anote o ID na resposta para que a pessoa possa retomá-lo depois.

Quando a pessoa pedir o log da conversa, preserve o diálogo disponível e acrescente um resumo breve, decisões e pendências. Trate esses registros como públicos: não inclua credenciais, segredos ou dados pessoais desnecessários.

Quando a pessoa citar um ID de conversa, procure o registro correspondente em `conversation-logs/` e use-o como contexto para retomar o trabalho. Não copie o registro para o site nem para um post.

## Separação entre site e arquivos internos

Os registros em `conversation-logs/`, este arquivo de skill e os demais arquivos de `.github/` são apenas para o repositório. Nunca os inclua em páginas, posts, feed ou outros recursos públicos do site. A configuração Jekyll exclui esses caminhos do site gerado.
