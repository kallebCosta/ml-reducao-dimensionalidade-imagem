# 🖼️ Projeto – Redução de Dimensionalidade em Imagens para Redes Neurais

![Python](https://img.shields.io/badge/Python-3.10-blue.svg)
![NumPy](https://img.shields.io/badge/NumPy-Arrays-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Imagens-green.svg)
![Colab](https://img.shields.io/badge/Google%20Colab-Notebook-yellow.svg)
![GitHub](https://img.shields.io/badge/GitHub-kallebCosta-black?logo=github)
![Status](https://img.shields.io/badge/Status-Concluído-success.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## 🚀 Abrir o Projeto no Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kallebCosta/ml-reducao-dimensionalidade-imagem/blob/main/notebooks/Redução_de_Dimensionalidade_em_Imagens_para_Redes_Neurais.ipynb)

---

## 📌 Sobre o Projeto

Este projeto implementa, de forma didática, a redução de dimensionalidade em imagens, convertendo:

- Imagem RGB → Grayscale (0 a 255)
- Imagem Grayscale → Binarização (0 e 255)

Essas transformações são essenciais para pré-processamento em visão computacional e redes neurais.

---

## 🎯 Objetivos do Desafio

- Ler e exibir uma imagem colorida
- Converter manualmente para tons de cinza
- Gerar imagem binarizada por threshold
- Demonstrar a redução de canais (RGB → 1 canal)
- Exibir os resultados no Colab
- Documentar o processo
- Publicar no GitHub

---

## 🧠 Conceitos Aplicados
✔️ Conversão para Grayscale
✔️ Binarização por Threshold

---


Threshold padrão utilizado: 127

---

## 🔍 Código Utilizado

### ✔️ Função RGB → Grayscale

def rgb_to_grayscale(img):
    r = img[:, :, 0]
    g = img[:, :, 1]
    b = img[:, :, 2]

    gray = 0.299 * r + 0.587 * g + 0.114 * b
    return gray.astype(np.uint8)

img_gray = rgb_to_grayscale(img_rgb)
plt.imshow(img_gray, cmap="gray")
plt.show()

### ✔️ Função de Binarização
def binarize(img, threshold=127):
    img_bin = np.where(img > threshold, 255, 0)
    return img_bin.astype(np.uint8)

img_bin = binarize(img_gray)
plt.imshow(img_bin, cmap="gray")
plt.show()

### 📁 Estrutura do Projeto
ml-reducao-dimensionalidade-imagem/
│
├─ notebooks/
│   └─ Redução_de_Dimensionalidade_em_Imagens_para_Redes_Neurais.ipynb
│
├─ imagens/
│   └─ (suas imagens)
│
├─ README.md
└─ requirements.txt

📸 Resultados

O notebook exibe automaticamente:
* Imagem Original (RGB)
* Imagem em Grayscale
* Imagem Binarizada


🛠️ Tecnologias Utilizadas
* Python 3.10
* NumPy
* OpenCV
* Matplotlib
* Google Colab
* Git / GitHub

✔️ Conclusão

O projeto demonstra conceitos essenciais de pré-processamento de imagens, incluindo:
* Redução de dimensionalidade
* Manipulação de pixels com NumPy
* Conversão RGB → Grayscale → Binarizada

Essas técnicas são fundamentais para visão computacional e redes neurais.

🚀 Próximos Passos
* Equalização de histograma
* Aplicação de filtros (blur, sharpen, median)
* Detecção de bordas (Sobel, Canny)
* Comparação com métodos nativos do OpenCV

🧑‍💻 Autor
Denis Kalleb O. Costa
GitHub: https://github.com/kallebCosta