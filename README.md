# Classificador de reclamações de compradores

Classifica avaliações reais de e-commerce pelo tipo de problema (atraso, produto errado, defeito…) e compara três abordagens no mesmo conjunto de teste:

| Abordagem | O que é |
|---|---|
| TF-IDF + regressão logística | modelo linear clássico, a linha de base |
| BERTimbau + fine-tuning | rede neural pré-treinada em português, ajustada com os rótulos |
| LLM zero-shot | modelo de linguagem grande, sem treino, só com a lista de categorias |

**Pergunta central:** com quantos exemplos rotulados um modelo pequeno chega perto de um LLM, e quanto custa cada caminho?

Plano completo e explicações: [iasmiin.github.io/classificador](https://iasmiin.github.io/classificador/)

## Status

**Etapa 2 de 4: Rótulos** (em andamento)

- [x] 1. Dados: baixar e explorar as avaliações ([exploração](notebooks/01_exploracao.ipynb), [leitura das reclamações](notebooks/02_leitura_reclamacoes.ipynb))
- [ ] 2. Rótulos: definir categorias e rotular 400 avaliações
- [ ] 3. Modelos: treinar e testar as três abordagens
- [ ] 4. Conclusão: comparar, analisar os erros e publicar

## Dados

Os dados **não** estão neste repositório. Para rodar o projeto:

1. Baixe o arquivo `olist_order_reviews_dataset.csv` do conjunto [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle).
2. Coloque o arquivo em `data/raw/`.

Os dados são da Olist, publicados sob a licença [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Como rodar

Requer Python 3.10 ou mais novo.

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
jupyter notebook
```

## Estrutura

```
data/raw/        dados originais (não versionados)
data/amostras/   ids das amostras usadas nas análises
notebooks/       análises, uma por etapa
```
