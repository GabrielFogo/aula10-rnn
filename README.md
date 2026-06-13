# Aula 10 — Redes Neurais Recorrentes (RNN)

Introdução às **Redes Neurais Recorrentes** aplicadas à análise de sentimento, usando
**PyTorch**. Inclui também o caderno de exercícios que integra a RNN com o Whisper.

## Tópicos abordados
- Tokenização e construção de vocabulário (com token `<UNK>` para palavras desconhecidas)
- Padding de sequências para tamanho fixo
- Camadas `nn.Embedding`, `nn.RNN` e `nn.Linear`
- Treinamento de classificação binária com `BCELoss` e otimizador Adam
- Inferência com `model.eval()` e `torch.no_grad()`

## Tecnologias
- PyTorch (`nn.RNN`, `nn.Embedding`, `nn.Linear`)
- openai-whisper (no caderno de exercícios)

## Arquivos
- `aula10.ipynb` — notebook da aula (teoria e construção da RNN)
- `rnn_exercicios.ipynb` — 7 exercícios: do vocabulário ao pipeline áudio → texto → sentimento

## Como executar
```bash
pip install torch openai-whisper
jupyter notebook aula10.ipynb
```
