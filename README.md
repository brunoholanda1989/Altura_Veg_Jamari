# Estimativa de Biomassa e Segmentação de Árvores Gigantes - Flona do Jamari (RO)

Este repositório contém o pipeline completo de **GeoAI** desenvolvido para identificar e segmentar indivíduos arbóreos de grande porte. O projeto integra dados de **Modelos Digitais de Altura (CHM)** com redes neurais convolucionais para automação do inventário florestal.

![Área de Estudo](data/assets/1_Área_de_estudo.png)



### Importância Estratégica e Metodológica
A integração de dados de **Modelos Digitais de Altura (CHM)** provenientes de sensores LiDAR com a **Verdade de Campo (Inventário Florestal)** é o pilar central deste projeto. Esta abordagem é crucial para garantir a acurácia na estimativa de biomassa e identificar as "Sentinelas de Carbono" da Amazônia.

## Histórico e Fluxo do Projeto

### 1. Pré-processamento e Benchmarking (RStudio)
Antes do treinamento da rede neural, foi realizado um benchmarking rigoroso no **RStudio** testando segmentadores clássicos. Foram filtradas árvores com altura mínima de **5 metros** para validação. No **VS Code**, cruzou-se os dados segmentados em diferentes estratos (10m, 15m e 20m) com o inventário real:

| Algoritmo | Taxa Médica de Acerto (10m - 20m) | Referência Bibliográfica |
|:---|:---:|:---:|
| **Watershed** | ~21.6% | Tradicional (Beucher) |
| **Dalponte** | ~25.0% | Dalponte et al. (2011) |
| **Silva** | **~25.4%** | Silva et al. (2016) |
| **Li** | ~24.9% | Li et al. (2012) |

> **Conclusão Técnica:** O algoritmo de **Silva (2016)** apresentou a melhor performance inicial, servindo como base para a geração dos 200 patches de treinamento.

### 2. Arquitetura e Performance da Rede Neural (YOLOv8-seg)
Para superar as limitações dos métodos clássicos, implementou-se uma rede YOLOv8-seg (Nano). Os resultados após 100 épocas demonstraram uma superioridade expressiva em relação aos métodos tradicionais:

* **Acurácia de Segmentação (mAP50):** **~83%** (Precisão no desenho das copas).
* **Precisão de Detecção:** **82%** (Confiabilidade na identificação).
* **Recall (Sensibilidade):** **81%** (Capacidade de encontrar as árvores na floresta densa).

![Criação de Patches](data/assets/2_Exemplo%20de%20Patche_Pre_processamento_Mascara_Silva2016.png)

### 3. Pós-Processamento e Reconstrução
![Mosaico Final](data/assets/2.1.mosaico_final_phd.png)
*Reconstrução espacial dos patches processados para análise em escala de unidade de manejo.*

### 4. Resultados e Mapeamento Final na UPA 11

| Visão Geral do Mapeamento | Destaque de Indivíduos |
|:---:|:---:|
| ![Mapa Geral](data/assets/3_MAPA_GIGANTES_JAMARI.png) | ![Destaque](data/assets/4_MAPA_GIGANTES_DESTAQUE.png) |

#### Destaque: A Árvore de 62 Metros
![Detalhe 62m](data/assets/5_MAPA_GIGANTE_62M_DETALHE.png)
*Identificação detalhada de um indivíduo emergente com 62 metros de altura, validado pelo cruzamento de dados LiDAR e IA.*

![Mapa Final UPA11](data/assets/6_MAPA_GIGANTES_IDENTIFICADAS_UPA11.png)

## Detalhes do Treinamento e Otimização GeoAI
* **Otimização de Polígonos (`overlap_mask=True`):** Essencial para lidar com a sobreposição de copas em florestas densas.
* **Estratégia de Aprendizado:** Learning Rate (`lr0=0.01`) e Momentum (`0.937`) ajustados para dados de CHM.
* **Robustez:** Uso de `mosaic=1.0` para treinar o modelo em diferentes contextos de iluminação e densidade.

## Tecnologias Utilizadas
* **Core:** Python, RStudio (Benchmarking), PyTorch e Ultralytics.
* **GIS Stack:** Rasterio, OpenCV, Matplotlib, GeoPandas.

---
**Autor:** Engenheiro Florestal Bruno - *Doutorado em Sensoriamento Remoto*