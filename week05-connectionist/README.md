# Fundamentos de redes neurais

## Caminho da semana

**Pré-requisito:** Semana 04 [Aprender uma relação, não decorar nomes](../week04-symbolic/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Diferencie o ganho da não linearidade do efeito de aumentar neurônios. Mostre pelo menos uma métrica fora do treino.

### UFV e Machine Learning A–Z nesta semana

- **UFV:** [ELT574](../ufv/ELT574.md), pp. 129–145. Leia perceptron, Adaline e retropropagação; siga o cálculo, não só a definição.
- **[Machine Learning A–Z](../ufv/MACHINE-LEARNING-A-Z.md):** **Seção 10, aulas 108–117.** Repita a soma ponderada e a ativação antes de usar bibliotecas. Use o XOR do notebook para mostrar o limite de uma fronteira linear e por que uma camada oculta faz diferença.
- **Antes de marcar como feita:** Explique por que a reta não separa XOR e o que o teste controla ao comparar 2, 4 e 8 neurônios.

Se já começou o assunto, pule só a parte que consegue demonstrar sem consultar e faça a prática que ficou pendente. As páginas são físicas, no volume consolidado quando indicado; ELT573 usa a apostila separada.

**Próxima etapa:** [Semana 06: Gradientes e otimizadores sem trocar o problema](../week06-connectionist/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Entenda os perceptrons, as funções de ativação e a retropropagação.
- Aprender sobre o teorema da aproximação universal.
- Implementar redes neurais do zero.

## Leituras
- *Aprendizagem profunda* - Ian Goodfellow et al., Capítulos 6 e 7.
- Redes neurais e aprendizagem profunda* - Michael Nielsen (on-line gratuito).
- "The Perceptron: Um modelo probabilístico" - Rosenblatt (1958).

## Practice
- Crie um perceptron e treine-o em uma tarefa de classificação simples.
- Implemente o backpropagation usando o NumPy.
- Visualize as funções de ativação (sigmoide, tanh, ReLU).

## Notas
- Reflita sobre os pontos fortes e as limitações dos perceptrons de camada única.
- Escreva sobre como a descida de gradiente afeta o aprendizado.
