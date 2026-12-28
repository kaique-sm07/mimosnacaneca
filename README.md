# Buquê na Caneca

Vitrine estática de kits, cestas e presentes montados na caneca, feita com Astro e preparada para publicação no GitHub Pages.

## Desenvolvimento

```bash
npm install
npm run dev
```

## Conteúdo

- Produtos: `src/data/products.json`
- Nome, telefone e links: `src/config/site.ts`
- Imagens locais: `public/images/products/`

O telefone do WhatsApp deve ser informado no formato internacional, somente com números. Troque também `base` em `astro.config.mjs` se o nome do repositório for diferente de `buques-na-caneca`.
