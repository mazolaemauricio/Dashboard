# Dashboard Farmácia Popular

## Publicação no GitHub Pages

1. Crie um repositório chamado `dashboard-farmacia-popular`.
2. Envie toda esta estrutura para o repositório.
3. Em **Settings > Pages**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/ (root)`.
5. Salve e aguarde a publicação.

## Atualização mensal

Abra `dados/dados.csv` e acrescente uma nova linha:

`mes,clientes_fp,somente_fp,fp_somente_valor,fp_outras,fp_outras_valor,outras_formas_valor`

Exemplo:

`08/2026,XXXX,XXXX,XXXX.XX,XXXX,XXXX.XX,XXXX.XX`

Depois faça o commit. O dashboard será atualizado automaticamente.

## Observação

O dashboard usa Chart.js e o plugin de rótulos via CDN. O usuário precisa estar conectado à internet para visualizar os gráficos.
