# UnForest — página de download

Site de divulgação do UnForest, jogo de educação ambiental feito como Trabalho Interdisciplinar de Ciência da Computação na PUC Minas.

## Estrutura

```
index.html   página completa (HTML, CSS e JS)
img/         logo, biomas, heróis e guardiões
```

## Link do APK

No fim do `index.html`, preencha:

```js
const LINK_DOWNLOAD = "";
```

com o link público do APK release (por exemplo, o asset de uma release do GitHub). Enquanto estiver vazio, os botões mostram um aviso de "em breve".

## Publicar com GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, pasta `/ (root)`.
