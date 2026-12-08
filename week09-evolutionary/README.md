# Algoritmos genéticos

## Caminho da semana

**Pré-requisito:** Semana 08 [Atenção e embeddings sem misturar os papéis](../week08-connectionist/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Indique o número de avaliações, a distância do ótimo e a variação entre sementes.

### UFV e Machine Learning A–Z nesta semana

- **UFV:** [ELT571](../ufv/ELT571.md), pp. 8–11, para situar o paradigma evolucionário. Para os operadores de um algoritmo genético, siga a teoria da semana.
- **[Machine Learning A–Z](../ufv/MACHINE-LEARNING-A-Z.md):** **Seção 11, aulas 140–146, apenas como método de avaliação.** Fixe critérios e separe ajuste de avaliação. Mutação, cruzamento e seleção vêm do notebook de evolução, não dessas aulas.
- **Antes de marcar como feita:** Mostre o ótimo de referência, o orçamento dos dois métodos e um caso em que a evolução não venceu a busca aleatória.

Se já começou o assunto, pule só a parte que consegue demonstrar sem consultar e faça a prática que ficou pendente. As páginas são físicas, no volume consolidado quando indicado; ELT573 usa a apostila separada.

**Próxima etapa:** [Semana 10: Evolua uma expressão que ainda possa explicar](../week10-evolutionary/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Compreender as funções de seleção, cruzamento, mutação e aptidão.
- Explorar a busca baseada em população e a convergência.
- Estudar a teoria do esquema e os blocos de construção.

## Leituras
- *An Introduction to Genetic Algorithms* (Uma introdução aos algoritmos genéticos) - Melanie Mitchell.
- “Genetic Algorithms in Search, Optimization, and Machine Learning” (Algoritmos genéticos em pesquisa, otimização e aprendizado de máquina) - David E. Goldberg.
- Tutoriais de introdução às bibliotecas DEAP ou PyGAD.

## Practice
- Implemente um AG para resolver um problema de otimização numérica.
- Use o DEAP ou o PyGAD para desenvolver soluções para o problema da mochila.
- Visualize a convergência das pontuações de aptidão ao longo das gerações.

## Notas
- Reflita sobre o equilíbrio entre exploration e exploitation.
- Escreva sobre os parâmetros do GA e seus efeitos.
