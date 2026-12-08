# Aprendizagem simbólica

## Caminho da semana

**Pré-requisito:** Semana 02 [A mesma conclusão por dois caminhos](../week02-symbolic/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Mostre regras extraídas, ganho da raiz e teste fora do treino.

### UFV e Machine Learning A–Z nesta semana

- **UFV:** [ELT573](../ufv/ELT573.md), material separado sobre árvores e avaliação. Não procure essa leitura no volume consolidado.
- **[Machine Learning A–Z](../ufv/MACHINE-LEARNING-A-Z.md):** **Seção 5, aulas 48–54, e seção 11, aulas 137–140.** Calcule a primeira divisão por ganho de informação no seu ID3 e compare com o exemplo de crédito. Depois use a mesma partição de dados para avaliar cada árvore.
- **Antes de marcar como feita:** Mostre onde a árvore se dividiu, qual incerteza diminuiu e se o resultado se mantém fora do treino.

Se já começou o assunto, pule só a parte que consegue demonstrar sem consultar e faça a prática que ficou pendente. As páginas são físicas, no volume consolidado quando indicado; ELT573 usa a apostila separada.

**Próxima etapa:** [Semana 04: Aprender uma relação, não decorar nomes](../week04-symbolic/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Saiba como os sistemas simbólicos realizam a generalização a partir de exemplos.
- Compreender árvores de decisão, ILP e aprendizagem baseada em conhecimento.
- Explorar a relação entre lógica e aprendizado de máquina.

## Leituras
- *Machine Learning* (Tom Mitchell), Capítulo 3 - Decision Trees (Árvores de decisão).
- "Symbolic Machine Learning: A Guide" - Pat Langley.
- Pesquisa sobre os algoritmos FOIL e ID3/C4.5.

## Prática
- Implemente o algoritmo de árvore de decisão ID3.
- Use o DecisionTreeClassifier do `scikit-learn` e extraia regras.
- Experimente um sistema ILP de código aberto, como o Aleph ou o TILDE.

## Notas
- Reflita sobre os pontos fortes e as limitações do aprendizado simbólico.
- Observe o viés indutivo necessário para o aprendizado de regras lógicas.
