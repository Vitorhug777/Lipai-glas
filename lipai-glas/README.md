# Classificação guiada por segmentação no GlaS

Projeto Final — Onboarding LIPAI (2S-2026) · Vitor Hugo Rocha Curcino

**Pergunta:** regiões de interesse obtidas por segmentação melhoram a classificação benigno × maligno de imagens histológicas em relação à imagem completa?

**Resposta:** não no GlaS. O recorte guiado teve F1-macro de 0,777 ± 0,128, contra 0,850 ± 0,076 da imagem completa (ΔF1 = −0,072, IC 95% bootstrap pareado [−0,119; −0,030]). Como as glândulas ocupam quase toda a imagem, o recorte preservou ~98% dela, e a diferença se concentrou em uma semente com treino interrompido cedo.

## Etapas

| Etapa | Modelo | Entrada | Resultado no teste (3 sementes) |
|---|---|---|---|
| 1. Classificação | MobileNetV3-Small (ImageNet, 1,52 M) | Imagem completa, 224×224 | F1-macro 0,850 ± 0,076 |
| 2. Segmentação | SegFormer-B0 (ImageNet, 3,71 M) | Imagem, 256×256 | Dice 0,896 ± 0,006 · IoU 0,819 ± 0,010 |
| 3. Classificação guiada | MobileNetV3-Small | Recorte pela máscara prevista + 15% | F1-macro 0,777 ± 0,128 |

## Estrutura

```
splits.csv                      divisão dos dados (treino 72 / validação 13 / teste 80), usada por todas as etapas
notebooks/
  TrabalhoFinalEntrega1.ipynb   Etapa 1: exploração, splits, classificação com imagem completa
  TrabalhoFinalEntrega2.ipynb   Etapa 2: segmentação com SegFormer-B0
  TrabalhoFinalEntrega3.ipynb   Etapa 3: recorte guiado, bootstrap pareado e McNemar
planilhas/
  P1_classificacao.xlsx         Etapa 1, uma linha por semente
  P2_segmentacao.xlsx           Etapa 2, uma linha por semente
  P2_por_imagem_etapa2.csv      Dice e IoU por imagem do teste
  P3_guiada.xlsx                Etapa 3 e controle (máscara real), uma linha por semente
  P4_por_imagem.csv             acerto/erro por imagem do teste nas Etapas 1 e 3, com o Dice
  comparacao_etapa1_etapa3.csv  ΔF1-macro com IC 95% (bootstrap pareado, 1.000 reamostragens)
  mcnemar_etapa1_etapa3.csv     teste de McNemar exato por semente
  tabela3_comparativa.csv       Tabela 3 do artigo
figuras/                        matrizes de confusão, exemplos de recortes, bootstrap e Fig. 2
artigo/                         artigo (PDF e LaTeX)
```

## Como reproduzir

1. Coloque `warwick_qu_dataset_released_2016_07_08.zip` (GlaS, site oficial da Universidade de Warwick) em `MyDrive/LIPAI/data/` e crie `MyDrive/LIPAI/outputs/` com o `splits.csv`.
2. Abra os notebooks no Google Colab, com GPU T4, e rode na ordem 1 → 2 → 3 (*Ambiente de execução → Executar tudo*).
3. Cada etapa lê o `splits.csv` e não refaz a divisão. Sementes 0, 1 e 2.

Ambiente usado: Google Colab, Tesla T4, torch 2.14.1, torchvision 0.29.1, transformers 5.22.1.

## Dataset

K. Sirinukunwattana et al., "Gland segmentation in colon histology images: The GlaS challenge contest", *Medical Image Analysis*, vol. 35, pp. 489–502, 2017. O dataset não é redistribuído neste repositório.
