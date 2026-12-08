# Programação genética

## Caminho da semana

**Pré-requisito:** Semana 09 [Uma busca genética precisa de comparação](../week09-evolutionary/README.md).

1. Leia a [nota de teoria](theory.md) e escreva em uma frase o que espera ver no experimento.
2. Abra o [notebook](notebook.ipynb), rode as células e faça a variação proposta.
3. Guarde a comparação, o resultado e uma limitação num registro curto.

**Você pode avançar quando:** Entregue uma expressão, erro fora do treino e comparação com o baseline. Separe o objetivo com penalização da métrica de teste.

### UFV e Machine Learning A–Z nesta semana

- **UFV:** [ELT571](../ufv/ELT571.md), pp. 8–11, e [ELT573](../ufv/ELT573.md), regressão na fonte separada. Evoluir uma expressão é o conteúdo específico desta semana.
- **[Machine Learning A–Z](../ufv/MACHINE-LEARNING-A-Z.md):** **Seção 14, aulas 171–178.** Use regressão linear como referência para a expressão evoluída; compare pelo mesmo erro absoluto médio em dados que nenhum dos dois métodos viu.
- **Antes de marcar como feita:** Mostre erro no teste e tamanho da expressão. Explique quando preferiria o modelo mais simples.

Se já começou o assunto, pule só a parte que consegue demonstrar sem consultar e faça a prática que ficou pendente. As páginas são físicas, no volume consolidado quando indicado; ELT573 usa a apostila separada.

**Próxima etapa:** [Semana 11: O que o método ganha com o mesmo orçamento?](../week11-evolutionary/README.md).

Os objetivos e as leituras originais abaixo continuam valendo. As práticas com ferramentas ou conjuntos maiores ficam como extensão após o laboratório inicial.


## Objetivos
- Saiba como os programas podem ser desenvolvidos.
- Compreender as representações baseadas em árvores e a mutação de programas.
- Explorar a regressão simbólica e a descoberta de funções.

## Leituras
- *Genetic Programming: On the Programming of Computers by Means of Natural Selection* (Programação genética: sobre a programação de computadores por meio da seleção natural) - Koza.
- Documentação do DEAP: Módulo GP.
- “A Field Guide to Genetic Programming” - Poli, Langdon, McPhee.

## Prática
- Desenvolva expressões simbólicas para ajustar os dados (regressão simbólica).
- Use o módulo GP do DEAP para a evolução da expressão.
- Tente evoluir as funções matemáticas para que correspondam aos conjuntos de dados.

## Notas
- Capture insights sobre representação de árvores e desafios de cruzamento/mutação.
- Reflita sobre o ajuste excessivo na programação genética.
