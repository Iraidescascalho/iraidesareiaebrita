# Iraides Areia, Cascalho e Brita

Site estático (uma página) para divulgação do negócio — areia, brita, cascalho, terra e limpeza de lote em Anápolis-GO. Sem backend, sem build: é só HTML, CSS e JS puros.

O site não vende nada online — todo botão de ação leva pro WhatsApp (`https://wa.me/5562992348371`) ou pra ligação (`tel:+5562992348371`).

## Estrutura

```
index.html      página única
css/styles.css  estilos
js/main.js      menu mobile + rodapé com o ano
assets/         pasta pra colocar fotos reais (caminhão, material, etc.)
```

## Trocar o número de telefone

O número aparece em vários lugares do `index.html`. Procure por `5562992348371` (formato internacional, sem espaços/traços) e troque em todas as ocorrências — são os links de `tel:` e `wa.me`.

## Adicionar fotos reais

Hoje o site usa só cores/ícones (sem fotos) pra ficar leve. Quando tiver as fotos:

1. Coloque os arquivos em `assets/` (ex: `assets/caminhao.jpg`).
2. No `index.html`, troque a `<div class="hero-visual">` ou a `<div class="about-photo">` por uma tag `<img>` apontando pro arquivo.

## Publicar no GitHub Pages

1. Suba os arquivos pro repositório (já configurado com o remote `Iraidescascalho/iraidesareiaebrita`):
   ```
   git add .
   git commit -m "Site inicial"
   git push
   ```
2. No GitHub, vá em **Settings > Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. O site fica disponível em `https://iraidescascalho.github.io/iraidesareiaebrita/`.

Se quiser um domínio próprio depois (tipo `iraidesareiaebrita.com.br`), é só configurar o DNS e adicionar um arquivo `CNAME` na raiz do projeto.
