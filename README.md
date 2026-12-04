# Site Unione Condomínios

Landing page estática, leve e sem formulários, feita para publicação gratuita no Cloudflare Pages. O conteúdo e os ativos visuais foram preservados a partir do site atual da Unione.

## Estrutura

- `public/index.html`: página principal
- `public/styles.css`: identidade visual e layout responsivo
- `public/*.webp` e `public/unione-logo.png`: imagens originais otimizadas
- `public/robots.txt`, `public/sitemap.xml` e `public/llms.txt`: descoberta e indexação
- `public/_headers`: segurança e cache
- `public/_redirects`: remoção de URLs antigas do WordPress

## Publicação no Cloudflare Pages

Crie um projeto no Cloudflare Pages ligado a este repositório e use:

- Framework preset: `None`
- Build command: em branco
- Build output directory: `public`

Depois associe o domínio `unionedigital.com.br`. Teste se:

1. `http(s)://unionedigital.com.br` redireciona para a versão canônica com HTTPS.
2. `www.unionedigital.com.br` redireciona para `unionedigital.com.br`.
3. `/robots.txt`, `/sitemap.xml` e `/llms.txt` respondem com status 200.
4. Os links do WhatsApp abrem o número `+55 11 91668-1824`.

## Manutenção

O site não depende de runtime, banco, CMS ou JavaScript. Para atualizar textos, edite diretamente `public/index.html`. Alterações de conteúdo que afetem endereço, serviço ou telefone também devem ser refletidas nos dados estruturados, no `llms.txt`, no rodapé e nos links de WhatsApp.

## SEO e privacidade

A página inclui dados estruturados `WebSite`, `ProfessionalService`, `Service` e `FAQPage`; metas canônicas e Open Graph; sitemap; arquivo para agentes de IA; e perguntas visíveis. Não há cookies, rastreadores, formulários ou coleta de dados no site.
