# Metaheurísticas

## Caminho da semana

**Pré-requisito:** Semana 10 [Evolua uma expressão que ainda possa explicar](../week10-evolutionary/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Documente o orçamento, a temperatura e como a variação muda ao alterar a vizinhança ou a taxa de resfriamento.

### UFV e Machine Learning A–Z nesta semana

- **UFV:** [ELT574](../ufv/ELT574.md), pp. 150–154, para estudar sensibilidade à inicialização no K-means. Isso é analogia de otimização, não recozimento ou ACO.
- **[Machine Learning A–Z](../ufv/MACHINE-LEARNING-A-Z.md):** **Seção 20, aulas 222–225, apenas como analogia.** Refaça o K-means com inicializações diferentes e registre a variação. No notebook, compare os métodos de busca com o mesmo orçamento. K-means não é um algoritmo evolucionário.
- **Antes de marcar como feita:** Separe o que veio da inicialização, da vizinhança e do orçamento, sem afirmar que são algoritmos equivalentes.

Se já começou o assunto, pule só a parte que consegue demonstrar sem consultar e faça a prática que ficou pendente. As páginas são físicas, no volume consolidado quando indicado; ELT573 usa a apostila separada.

**Próxima etapa:** [Semana 12: É possível evoluir os pesos de uma rede?](../week12-evolutionary/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Estudar estratégias de otimização global: Recozimento simulado, PSO, ACO.
- Entenda as paisagens, os ótimos locais e a busca estocástica.
- Comparar a metaheurística com a otimização tradicional de ML.

## Leituras
- *Essentials of Metaheuristics* (Fundamentos da Metaheurística) - Sean Luke (livro eletrônico gratuito).
- “Uma breve revisão da metaheurística” - Talbi (2015).
- Tutoriais sobre PySwarm e Simulated Annealing em SciPy.

## Prática
- Resolva um problema do tipo TSP usando PSO ou ACO.
- Compare os resultados com um algoritmo genético.
- Analise o desempenho em cenários ruidosos ou enganosos.

## Notas
- Descreva as diferenças nos mecanismos de exploração.
- Observe os comportamentos de convergência e as funções de randomização.
