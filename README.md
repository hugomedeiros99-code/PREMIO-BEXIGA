# Bexiga Premiada - Tecnohold

Aplicativo de campanha comercial (HTML único, sem dependências).

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (ex.: `bexiga-premiada`), público.
2. Envie `index.html` e `README.md` (Add file > Upload files > Commit).
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, pasta `/ (root)` > Save.
4. Em ~1 minuto o link aparece: `https://SEU-USUARIO.github.io/bexiga-premiada/`
Qualquer pessoa abre sem login.

## Regras
- Cada rodada (mês) tem conjunto fechado de prêmios: 50% R$ 50, 30% R$ 60, 20% R$ 70 (10 bexigas = 5/3/2).
- Sorteio sem reposição: acabou o R$ 70, nenhum outro aparece.
- Embaralhamento aleatório (crypto), sem privilégio por ordem ou vendedor.
- Cada rodada é independente; "Encerrar rodada e iniciar nova" guarda a anterior.

## Atenção
Os dados ficam no navegador do aparelho (localStorage). Conduza a campanha sempre do mesmo aparelho/navegador e baixe o CSV ao fim de cada rodada.
