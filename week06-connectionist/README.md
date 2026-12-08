# Redes profundas

## Caminho da semana

**Pré-requisito:** Semana 05 [O que a camada oculta consegue aprender?](../week05-connectionist/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Relate a razão entre gradientes e compare perdas sob o mesmo número de avaliações. O quadrático não é uma rede treinada.

### UFV e Machine Learning A–Z nesta semana

- **UFV:** [ELT575](../ufv/ELT575.md), pp. 186–192. Escolha um tema de treino: gradientes, otimizadores ou regularização.
- **[Machine Learning A–Z](../ufv/MACHINE-LEARNING-A-Z.md):** **Seção 10, aulas 118–125 e 130; seção 11, aula 142.** Compare a perda mantendo dados e inicialização fixos. Mude só a taxa ou o otimizador. O gradiente indica uma direção local; não garante o mínimo global.
- **Antes de marcar como feita:** Explique qual hipótese separa o efeito da taxa de aprendizado do efeito do otimizador.

Se já começou o assunto, pule só a parte que consegue demonstrar sem consultar e faça a prática que ficou pendente. As páginas são físicas, no volume consolidado quando indicado; ELT573 usa a apostila separada.

**Próxima etapa:** [Semana 07: Convolução encontra padrões; recorrência carrega estado](../week07-connectionist/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Entenda as redes profundas feedforward e sua otimização.
- Saiba mais sobre gradientes de fuga, inicialização e normalização de lotes.
- Explore otimizadores como Adam, RMSProp e SGD.

## Leituras
- *Aprendizagem profunda* - Ian Goodfellow, Capítulos 8-10.
- “A Brief Survey on Deep Learning” (Uma breve pesquisa sobre aprendizagem profunda) - LeCun, Bengio, Hinton (Nature 2015).
- “Understanding the difficulty of training deep feedforward networks” (Entendendo a dificuldade de treinar redes profundas feedforward) - Glorot &amp; Bengio (2010).

## Prática
- Treine uma rede neural profunda usando PyTorch ou TensorFlow.
- Explore como a profundidade da camada afeta o desempenho no MNIST ou no CIFAR-10.
- Faça experiências com otimizadores e programações de taxa de aprendizado.

## Notas
- Observe os desafios e as técnicas para estabilizar o treinamento profundo.
- Resuma a função das estratégias de normalização e inicialização.
