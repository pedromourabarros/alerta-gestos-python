# Alerta de emergência por gestos em Python

## 📘 Descrição do Problema
Durante quedas de energia, a comunicação se torna limitada. Em locais como hospitais, residências com idosos ou pessoas com deficiência, pode ser difícil pedir ajuda. Pensando nisso, o projeto propõe uma forma alternativa e acessível de sinalizar uma emergência com um simples gesto.

## 💡 Visão Geral da Solução
Este projeto utiliza **Python**, **OpenCV**, **MediaPipe** e **Pygame** para detectar um gesto de "mão aberta" pela webcam. Ao reconhecer o gesto, o sistema:
- Exibe uma mensagem de alerta visual na tela
- Emite um som de alarme (`alerta.mp3`)
- Funciona offline, sem necessidade de conexão com a internet
- Pode ser executado até com a câmera do celular (via Iriun Webcam)

## ⚙️ Instruções de Execução

### Preparar e executar

O protótipo usa a webcam, a saída de áudio e a API `mp.solutions.hands` do MediaPipe. Use uma versão que inclua essa API.

```bash
git clone https://github.com/pedromourabarros/alerta-gestos-python.git
cd alerta-gestos-python
python -m venv .venv
```

No Windows com PowerShell, execute na pasta do projeto

```powershell
.\.venv\Scripts\python.exe -m pip install mediapipe==0.10.21 opencv-contrib-python pygame
.\.venv\Scripts\python.exe main.py
```

No Linux ou macOS, use o interpretador do ambiente virtual

```bash
.venv/bin/python -m pip install mediapipe==0.10.21 opencv-contrib-python pygame
.venv/bin/python main.py
```

> ⚠️ Certifique-se de que o arquivo `alerta.mp3` esteja na mesma pasta do `main.py`.

---

## 🎥 Vídeo Demonstrativo

🔗 [Clique aqui para assistir no YouTube](https://youtu.be/ma0CJU2U-bs)

---

## 🖼️ Figura de Funcionamento

Abaixo, uma captura do funcionamento do sistema:

![demonstração](./image.png)

---

## 💻 Código Fonte

O código principal está no arquivo [`main.py`](./main.py), responsável por:

- Capturar vídeo da webcam
- Processar com MediaPipe para reconhecer a mão
- Detectar o gesto de emergência (mão aberta com 4 ou mais dedos)
- Exibir mensagem de alerta e tocar som via pygame

---

## 👥 Integrantes

- Pedro Moura Barros – RM550260  
- Rodrigo Fernandes dos Santos – RM98896  

---
