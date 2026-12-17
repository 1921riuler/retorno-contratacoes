# Retorno das contratações

Mostra quanto cada reforço da Série A custou de 2022 a 2026, segundo o Transfermarkt, e quanto jogou e rendeu no clube, segundo a API-Football. Inclui taxas de acerto por preço, idade e origem, ranking dos clubes e listas de melhores e piores compras.

Página: https://1921riuler.github.io/retorno-contratacoes/

- **Método:** [base-futebol-br/analises/contratacoes](https://github.com/1921riuler/base-futebol-br/tree/main/analises/contratacoes).
- **Dados:** transfermarkt-datasets (CC0) e API-Football. Só métricas derivadas são publicadas.

## Como atualizar

1. Baixe de novo os arquivos do transfermarkt-datasets para `fut_data/dados/externo`.
2. Rode `python analises/contratacoes/analise.py ../retorno-contratacoes/dados.json` na base.
3. Faça o commit do `dados.json`.
