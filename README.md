<p align="center">
  <img src="assets/banner.png" width="100%" alt="Educational Transformer">
</p>

O Educational Transformer é um projeto de código aberto voltado ao estudo e à implementação da arquitetura Transformer, apresentada no paper [Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762).

O projeto busca aproximar a teoria da prática por meio de uma implementação do zero em PyTorch, acompanhada de notebooks explicativos que abordam os fundamentos matemáticos e computacionais de cada componente da arquitetura.

Além da implementação, o repositório explora as diferentes etapas de desenvolvimento de um modelo de tradução automática neural (NMT), desde o pré-processamento dos dados e a tokenização até o treinamento, a avaliação e a inferência.

Seu principal propósito é servir como material de estudo para estudantes e desenvolvedores interessados em compreender o funcionamento interno dos Transformers, estabelecendo uma base para o estudo de arquiteturas modernas de modelos de linguagem.

## Instalação

Requisitos: Python 3.14+ e uv.

```bash
git clone https://github.com/ianguillerdev/educational-transformer.git
cd educational-transformer
uv sync
uv run jupyter lab
```

## Estrutura e utilização

- `notebooks/01-transformer-components`: componentes fundamentais da arquitetura.
- `notebooks/02-transformer-architecture`: implementação do Encoder, Decoder e Transformer.
- `notebooks/03-data-pipeline`: processamento dos dados, tokenização, treinamento e tradução.
- `src/`: implementação da arquitetura e funções de treinamento.
- `models/`: checkpoint do modelo treinado.

Para fins educacionais, recomenda-se seguir a ordem numérica dos notebooks.

## Modelo e resultados

## Resultados do treinamento

O treinamento foi monitorado utilizando o Weights & Biases (W&B), acompanhando a evolução da função de perda, perplexidade e taxa de aprendizado.

O modelo foi treinado durante 10 épocas, com early stopping para evitar o prolongamento do treinamento sem melhorias na validação.

<p align="center">
  <img src="assets/training_metrics.png" width="100%" alt="Training Metrics">
</p>

A arquitetura foi utilizada para treinar um modelo de tradução automática de inglês para português.

| Configuração | Valor |
|---|---:|
| Tarefa | Tradução EN–PT |
| Parâmetros | ~9 milhões |
| Dimensão do modelo | 256 |
| Dimensão da FFN | 1024 |
| Attention Heads | 4 |
| Encoder Layers | 2 |
| Decoder Layers | 2 |
| Dropout | 0,1 |
| Batch Size | 128 |
| BLEU-4 (validação) | 44,44 |

### Exemplos de tradução

| Entrada | Tradução gerada |
|---|---|
| I love you. | Eu te amo. |
| I'm tired. | Estou cansado. |
| I need to study more. | Eu preciso estudar mais. |
| I need somebody. | Eu preciso de alguém. |

Os resultados são experimentais e refletem o caráter educacional do projeto, não tendo como objetivo competir com modelos de tradução de estado da arte.

### Proximos Passos:

- [ ] Finaliza e refinar as explicações nos notebooks
- [ ] Mostrar resultados do modelo já treinado com 54 Milhões de parâmetros
- [ ] Retreinar em um dataset maior 
- [ ] Treinar um modelo ainda maior