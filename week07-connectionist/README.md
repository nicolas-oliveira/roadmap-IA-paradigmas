# CNNs e RNNs

## Caminho da semana

**Pré-requisito:** Semana 06 [Gradientes e otimizadores sem trocar o problema](../week06-connectionist/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Mostre quais posições respondem à borda e por que inverter a sequência muda o estado final.

**Próxima etapa:** [Semana 08: Atenção e embeddings sem misturar os papéis](../week08-connectionist/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Estudar camadas convolucionais, pooling e modelagem temporal.
- Compreender a modelagem de sequência com RNNs, GRUs e LSTMs.
- Aprender como as CNNs se aplicam a imagens e as RNNs a textos/séries temporais.

## Leituras
- *Deep Learning* - Goodfellow, Capítulos 9 e 10.
- “Memória longa de curto prazo” - Hochreiter &amp; Schmidhuber (1997).
- “ImageNet Classification with Deep Convolutional Networks” (Classificação ImageNet com redes convolucionais profundas) - Krizhevsky et al. (2012).

## Prática
- Crie uma CNN para classificação de imagens usando um pequeno conjunto de dados.
- Treine uma RNN para previsão de sequência (por exemplo, modelagem de linguagem em nível de caractere).
- Visualize filtros e ativações das camadas da CNN.

## Notas
- Observe as diferenças na tendência indutiva entre CNNs e RNNs.
- Reflita sobre o problema do gradiente de desaparecimento em RNNs.
