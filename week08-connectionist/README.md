# Transformers and Embeddings

## Caminho da semana

**Pré-requisito:** Semana 07 [Convolução encontra padrões; recorrência carrega estado](../week07-connectionist/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Mostre os pesos, confira a invariância à permutação conjunta e explique por que o exemplo posicional não é uma implementação completa de Transformer.

### UFV e Machine Learning A–Z nesta semana

- **UFV:** [Suplemento de IA generativa](../ufv/LLMS.md), pp. 294–342, para modelos de linguagem e recuperação. Use a teoria desta semana para a mecânica de atenção.
- **[Machine Learning A–Z](../ufv/MACHINE-LEARNING-A-Z.md):** **Seção 24, aulas 252–255.** Replique uma busca literal com spaCy e depois troque a frase por uma paráfrase sem o termo exato. Compare com os embeddings do laboratório. A busca lexical é o controle, não um modelo de atenção.
- **Antes de marcar como feita:** Explique a diferença entre consulta, chave e valor e mostre um contraexemplo de similaridade puramente lexical.

Se já começou o assunto, pule só a parte que consegue demonstrar sem consultar e faça a prática que ficou pendente. As páginas são físicas, no volume consolidado quando indicado; ELT573 usa a apostila separada.

**Próxima etapa:** [Semana 09: Uma busca genética precisa de comparação](../week09-evolutionary/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Aprender a arquitetura do Transformer e a autoatenção.
- Explorar os embeddings de palavras e frases (Word2Vec, GloVe, BERT).
- Estudar os mecanismos de atenção e a codificação posicional.

## Leituras
- "Attention is All You Need" (Atenção é tudo o que você precisa) - Vaswani et al. (2017).
- “BERT: pré-treinamento de transformadores bidirecionais profundos” - Devlin et al. (2018).
- The Illustrated Transformer* (O transformador ilustrado) - Jay Alammar.

## Practice
- Use Hugging Face Transformers para executar o BERT ou o DistilBERT.
- Treine um pequeno modelo de transformador usando `transformers` + `datasets`.
- Explore a similaridade semântica usando embeddings de sentença.

## Notas
- Capture como os transformadores diferem dos RNNs em termos de arquitetura e desempenho.
- Observe os paradigmas de pré-treinamento e ajuste fino.
