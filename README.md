# 🎤 UltraSinger (Karaoke Factory)

O **UltraSinger** é uma ferramenta automática baseada em Inteligência Artificial para a criação de ficheiros de Karaoke no formato **UltraStar**. O sistema processa áudio ou links de vídeo para gerar letras transcritas, deteção de notas musicais (pitch) e separação de faixas vocal/instrumental.

---

## 🌟 Funcionalidades

* **Separação Vocal:** Utiliza o motor `Demucs` para separar a voz do acompanhamento instrumental.
* **Transcrição Automática:** Integração com `OpenAI Whisper` para converter voz em texto com precisão temporal.
* **Deteção de Pitch:** Algoritmo `CREPE` para identificar notas musicais e convertê-las em notação UltraStar.
* **Hifenização:** Separação silábica automática para suporte a múltiplos idiomas.
* **Modo Automático:** Suporte para ficheiros locais (MP3, WAV) e URLs do YouTube.
* **Geração de Partituras:** Criação de PDFs de partituras através da integração com o MuseScore.

---

## 🚀 Instalação

### Pré-requisitos
* **Python 3.12+**.
* **FFmpeg & FFprobe:** Essenciais para a manipulação de áudio.
* **Dependências Python:** Instaláveis via `pip install -r requirements.txt`.

---

## 🛠️ Utilização (Usage)

O UltraSinger pode ser operado via linha de comandos com diversos parâmetros para personalizar o processamento.

### 1. Modo Interativo
Este é o modo mais simples para novos utilizadores, onde o programa pergunta as definições passo a passo:
```bash
python karaoke_factory.py --interactive
