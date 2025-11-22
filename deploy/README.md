# Como Publicar seu Aplicativo "Memória Viva"

Seu aplicativo está pronto para ser publicado na internet! Como ele é um arquivo único, o processo é muito simples.

Abaixo estão duas opções gratuitas e rápidas:

## Opção 1: Netlify Drop (Mais Fácil e Rápido)

1. Acesse o site: [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Abra a pasta do seu projeto no seu computador.
3. Localize a pasta chamada **`deploy`** (que eu acabei de criar para você).
4. **Arraste e solte** a pasta `deploy` inteira para a área indicada no site do Netlify.
5. Aguarde alguns segundos e o site gerará um link (ex: `https://wonderful-site-123456.netlify.app`).
6. Pronto! Você pode compartilhar esse link com qualquer pessoa.

## Opção 2: GitHub Pages (Se você usar GitHub)

1. Crie um novo repositório no GitHub.
2. Envie o conteúdo da pasta `deploy` para esse repositório.
3. Vá nas configurações do repositório (Settings) -> Pages.
4. Em "Source", selecione "Deploy from a branch" e escolha a branch `main` (ou `master`) e a pasta `/root`.
5. Salve e aguarde o link ser gerado.

---
**Observação:** O arquivo principal dentro da pasta `deploy` foi renomeado para `index.html` para garantir que os servidores web o reconheçam automaticamente como a página inicial.
