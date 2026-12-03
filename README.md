# Dark Age Marxism — GitHub Pages

Site estático em HTML/CSS, pronto para publicar no GitHub Pages. A estética mantém a proposta Dark Academic (preto/grafite, marfim, vermelho escuro e tipografia serifada), enquanto a arquitetura editorial separa as áreas de publicação.

## Estrutura editorial

- **Journal** — revista, volumes/números, artigos e resenhas.
- **Margins** — notas e ensaios longos.
- **Dossier** — coleções de pesquisa, documentos e referências.
- **Diwan** — blog cronológico, comentários, traduções e resenhas.
- **Podcast** — episódios, temporadas, transcrições e materiais.
- **Arquivo** — índice geral por área e coleção.
- **Publicar** — diretrizes e instruções de submissão.
- **News** — área de notícias/anúncios destacada na página inicial.

As publicações de exemplo são marcadores editoriais demonstrativos, não conteúdo importado do CTWG. Substitua títulos, datas, autores, resumos e links pelos materiais do seu projeto.

## Publicar no GitHub Pages

1. Crie um repositório público chamado `SEU-USUARIO.github.io`.
2. Extraia o ZIP e envie **o conteúdo da pasta** para a raiz do repositório (index.html deve ficar na raiz).
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione `main` e `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação e acesse `https://SEU-USUARIO.github.io`.

## Como adicionar uma publicação

1. Duplique `articles/article-example.html` e dê um nome ao arquivo, por exemplo `artigo-critica-do-valor.html`.
2. Edite título, resumo, autoria, data, seções e referências.
3. Adicione um cartão na página da área correspondente (`journal/index.html`, `margins/index.html`, `dossier/index.html`, `diwan/index.html` ou `podcast/index.html`).
4. Para novos artigos, use links relativos como `../articles/nome-do-artigo.html`.

## Observações técnicas

- Não há banco de dados nem painel administrativo: GitHub Pages hospeda arquivos estáticos.
- Para comentários, formulários ou busca avançada, será necessário integrar um serviço externo ou adicionar JavaScript.
- Os links externos do Google Fonts dependem de conexão com a internet; o site continua funcional sem eles, usando fontes alternativas.
- Para um domínio próprio, configure-o em **Settings → Pages → Custom domain** e ajuste o DNS.
