# Experimento com Tiny NeRF para Geração 3D

## Visão Geral

Este projeto foi desenvolvido na disciplina de Computação Gráfica com o objetivo de estudar o funcionamento do modelo **NeRF (Neural Radiance Fields)** aplicado à reconstrução e síntese de cenas 3D a partir de múltiplas imagens 2D.

O experimento utilizou inicialmente o modelo **Tiny NeRF**, uma versão simplificada do NeRF original, treinada com o conjunto de dados `tiny_nerf_data.npz`, contendo imagens de uma escavadeira Lego. Posteriormente, o dataset foi substituído por outro conjunto proveniente do **Synthetic NeRF Dataset**, permitindo avaliar o comportamento do modelo em diferentes cenas sintéticas.

O NeRF representa uma cena 3D como um campo volumétrico contínuo aprendido por uma rede neural MLP (Multi-Layer Perceptron), capaz de prever densidade e cor para qualquer ponto do espaço.

# Objetivos

- Compreender o funcionamento do modelo NeRF;
- Implementar e treinar o Tiny NeRF;
- Realizar renderização de novas vistas da cena;
- Avaliar a influência do dataset no processo de treinamento;
- Comparar resultados obtidos com diferentes conjuntos de dados sintéticos.

---

---
### Resultado do modelo sem alteração do conjunto de dados

![Tiny NeRF - Lego](gifs/rgb_video.gif)

---
### Resultado do modelo para o objeto Cadeira

![Tiny NeRF - Chair](gifs/chair_8D_600epochs.gif)

---

### Treinamento do objeto Lego

![Tiny NeRF - train lego](images/their_validation_psnr_lego.png)

---

### Treinamento do objeto Cadeira

![Tiny NeRF - train lego](images/our_validation_psnr_8D_chair.png)

---

## Referência do Dataset

### Objeto escavadeira

O conjunto de dados utilizado neste experimento foi obtido a partir da plataforma Kaggle, contendo os arquivos necessários para treinamento do modelo Tiny NeRF.

### Dataset

HUABROTHER. *Tiny NeRF Data*. Kaggle, 2021. Disponível em:

<https://www.kaggle.com/datasets/huabrother/tiny-nerf-data>

### Descrição

O dataset inclui:

- imagens RGB da cena;
- poses das câmeras;
- parâmetros de distância focal;
- arquivo `tiny_nerf_data.npz` utilizado no treinamento do modelo Tiny NeRF.

A cena principal representa uma escavadeira Lego capturada de múltiplos ângulos para reconstrução volumétrica e síntese de novas vistas.

### Objeto Cadeira e outros

NGUYENHUNG1903. *NeRF Synthetic Dataset*. Kaggle, 2023. Disponível em:

<https://www.kaggle.com/datasets/nguyenhung1903/nerf-synthetic-dataset>

### Descrição

O dataset contém cenas sintéticas amplamente utilizadas em pesquisas sobre **Neural Radiance Fields (NeRF)** e síntese de novas vistas, incluindo:

- imagens RGB renderizadas;
- poses calibradas das câmeras;
- arquivos de transformação (`transforms.json`);
- múltiplas cenas 3D sintéticas para treinamento e teste.

### Exemplos de cenas disponíveis

- Chair
- Drums
- Ficus
- Hotdog
- Lego
- Materials
- Mic
- Ship

O dataset foi utilizado para substituir o conjunto `tiny_nerf_data.npz`, permitindo avaliar o comportamento do Tiny NeRF em diferentes ambientes sintéticos e comparar os resultados de reconstrução volumétrica.