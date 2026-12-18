---
name: doxa-newsletter
description: Gerencia os relatórios editoriais, os registros de conversa e o fluxo de publicação do Doxa Report.
---

# Fluxo editorial do Doxa Report

Este repositório contém um site GitHub Pages e materiais internos do projeto. Antes de alterar arquivos, confira o estado atual do repositório e preserve qualquer conteúdo existente.

## Publicar um relatório

Só inicie quando a pessoa pedir explicitamente `/publicar`. Use a versão final aprovada do relatório sem inventar trechos nem alterar o sentido ou a voz da pessoa. Antes de criar qualquer branch ou pull request, pergunte no chat: **“Quem vai aprovar o pull request: você ou eu?”**. Não prossiga até a pessoa escolher. Se o título não estiver claro, pergunte também antes de preparar a publicação.

1. Crie uma branch a partir de `main`, com nome como `report/AAAA-MM-DD-slug`.
2. Crie uma pasta por relatório em `_posts/<slug>/`, contendo um arquivo Markdown nomeado `AAAA-MM-DD-titulo-em-kebab-case.md` e uma pasta `assets/` para os recursos daquele relatório. Use front matter Jekyll `layout: post`, `title`, `date`, `categories`, `excerpt` e, quando aplicável, `pillars`. Não crie cópias ou links simbólicos do Markdown na raiz de `_posts/`.
3. Use as categorias `Política`, `Tecnologia` ou `Análise`. Se a pessoa não fornecer a data, use a data atual no fuso `America/Sao_Paulo`. Gere um slug ASCII, em letras minúsculas, a partir do título.
4. Inclua imagens com texto alternativo descritivo. Guarde os arquivos originais em `_posts/<slug>/assets/`; crie para cada imagem publicada um link simbólico em `assets/` na raiz que aponte ao arquivo original, usando `<slug>-<nome-do-arquivo>` no nome público para evitar colisões. No Markdown, referencie `/assets/<slug>-<nome-do-arquivo>.png`. Não modifique nem duplique o arquivo original.
5. Se o relatório tiver frases-chave curtas para destacar, inclua-as como lista de strings no campo opcional `pillars`. O layout mostra-as num painel lateral “Pilares”; sem `pillars`, não mostra painel.
6. Revise o texto, os metadados, os links e os assets. O corpo do artigo é justificado e as imagens ficam centralizadas, com 80% da largura do texto.
7. Faça commit na branch, envie-a ao GitHub e abra um pull request para `main`. O pull request é obrigatório para cada relatório e deve apontar o título, a categoria, os assets e o resumo das alterações.
8. Aguarde a aprovação escolhida antes de mesclar: se a pessoa escolheu aprovar, forneça o link do PR e espere a aprovação dela no GitHub; se escolheu o assistente, revise as alterações e registre uma aprovação no PR. Não mescle sem uma aprovação efetiva. Se as permissões do GitHub impedirem o assistente de aprovar, informe isso e aguarde a aprovação da pessoa.
9. Só depois da aprovação, mescle o PR, aguarde o workflow do GitHub Pages e informe URL do relatório e do PR. Confirme que o relatório aparece uma única vez na página inicial e que as imagens estão disponíveis. Nunca diga que publicou antes de confirmar o deploy; se algum passo falhar, explique o erro e deixe o PR sem mesclar.

A marca é **Doxa Report**, não “Dox Report”; o slogan é “Opinião sintética sobre o poder.” (uma piada). Os temas são política, tecnologia e dinheiro. O GPT pode apoiar a redação e a estrutura, mas análises, perspectivas, vieses e decisões editoriais são humanos.

## Registrar e reabrir conversas

Não salve conversas automaticamente. Só crie ou atualize um registro quando a pessoa disser que a conversa terminou e pedir para salvar o log. Salve cada log como Markdown (`.md`) em `conversation-logs/`, com um ID curto e estável e a data no nome do arquivo; anote o ID na resposta para que a pessoa possa retomá-lo depois.

Quando a pessoa pedir o log da conversa, preserve o diálogo disponível e acrescente um resumo breve, decisões e pendências. Trate esses registros como públicos: não inclua credenciais, segredos ou dados pessoais desnecessários.

Quando a pessoa citar um ID de conversa, procure o registro correspondente em `conversation-logs/` e use-o como contexto para retomar o trabalho. Não copie o registro para o site nem para um post.

## Separação entre site e arquivos internos

Os registros em `conversation-logs/`, este arquivo de skill e os demais arquivos de `.github/` são apenas para o repositório. Nunca os inclua em páginas, posts, feed ou outros recursos públicos do site. A configuração Jekyll exclui esses caminhos do site gerado.
