# UFV e Machine Learning A a Z: o que cada curso acrescenta

A UFV e o roadmap seguem uma visão mais ampla da IA clássica, próxima à de Russell e Norvig. O [Machine Learning e Data Science com Python de A a Z](https://www.udemy.com/course/machine-learning-e-data-science-com-python-y/) aprofunda a prática com dados, modelos e métricas. Nenhum substitui o outro. Há sobreposição em temas como árvores, redes, agrupamento e reforço; nesses casos, faça uma prática que aproveite as duas fontes, não duas vezes a mesma introdução.

As referências abaixo usam a numeração visível no curso. Consulte os [materiais oficiais do instrutor](https://iaexpert.academy/recursos/recursos-do-curso-machine-learning-e-data-science-com-python-de-a-a-z/). Este roteiro não redistribui as aulas, os notebooks, as soluções ou as bases do curso.

| Primeiro, na UFV ou no roadmap | Depois, na Udemy | O que fazer com os dois |
| --- | --- | --- |
| [ELT571](ELT571.md) e semanas 1–4: paradigmas e representação; o roteiro ensina inferência e regras escritas | Seção 6, aulas 62–66: OneR e PRISM aprendem regras de classificação; seção 17, aulas 203–207: associação em transações | Dê um exemplo de regra lógica e outro de regra aprendida. Verifique o que cada uma permite concluir. |
| [ELT572](ELT572.md): programação e manipulação de dados em Python, R e Octave | Seção 3, aulas 14–30: dados de crédito/censo, ausências, codificação, escala e partição | Monte o pré-processamento em Python, ajustando transformações no treino. Repita uma operação curta em R ou Octave para comparar. |
| [ELT573](ELT573.md), em apostila separada: estatística, associação e regressão | Seções 5, 11 e 14: árvores, avaliação de classificação e métricas de regressão | Compare um baseline e um modelo no mesmo teste. Matriz de confusão para classes; erro absoluto médio para valores. |
| [ELT574](ELT574.md): modelos e algoritmos, incluindo Adaline e lógica fuzzy | Seções 9, 10, 20 e 23: SVM, perceptron e MLP, K-means e Q-learning | Use os exemplos para testar decisões de implementação. Q-learning aprofunda reforço; não é uma aula de evolução. |
| [ELT575](ELT575.md): CNN, RNN/LSTM, autoencoders e transferência | Seção 10, aulas 108–130: perceptron, camadas, gradiente e retropropagação | Implemente ou reproduza uma atualização simples e explique como ela muda a perda. Use a UFV para as arquiteturas que não são ensinadas nessa seção. |
| [ELT576](ELT576.md): amostragem, Fourier, filtros e sistemas | Seção 30, aulas 309–315: decomposição da série, ARIMA e Prophet | Diferencie filtrar um sinal existente de prever valores futuros. Avalie a previsão num corte posterior ao treino. |
| [ELT577](ELT577.md): proposta de valor, Canvas e piloto | Os estudos de caso ajudam a prototipar, mas não substituem o trabalho de produto | Antes de treinar, defina como a previsão mudaria uma decisão e quando o piloto deveria parar. |
| [ELT578](ELT578.md): classificação de imagens e CNNs | Seção 25, aulas 272–280: cascata de detecção, reconhecimento e rastreamento | Não compare a acurácia de uma CNN que classifica imagens com a de um detector que localiza rostos. Para comparar modelos, escolha a mesma tarefa e métrica. |
| [ELT579](ELT579.md): montar e justificar um pipeline completo | Seções 26–29: reamostragem, seleção de atributos, redução de dimensionalidade e outliers | Mude um componente por vez. Use o exercício 286 como estudo de caso: reamostre só o treino, mantenha o teste intocado e confira o recall por classe, não só a acurácia. |
| [Suplemento de IA generativa](LLMS.md) e semana 8: atenção e busca semântica | Seção 24, aulas 252–255: análise lexical e busca de termos com spaCy | Comece pela busca literal e teste uma paráfrase; use a falha observada para justificar o uso de embeddings. |
| Semanas 9–12: algoritmos genéticos, programação genética e comparação de buscas | Seção 11 para avaliação, seção 14 para regressão, seção 20 para inicialização e seção 10 para referência por gradiente | Reaproveite as referências de comparação. Os métodos evolucionários seguem no roadmap. |

**Para retomar sem recomeçar:** escolha a primeira prática acima que ainda não consegue explicar e reproduzir. Consulte a base da UFV, faça a prática correspondente da Udemy se houver e feche com o exercício original da semana.

## Laboratórios visuais e interativos

O eixo do roadmap é conceitual: organizar as grandes áreas da IA, os problemas que elas tratam e os paradigmas usados para resolvê-los. Os laboratórios abaixo são exemplos de apoio, no espírito do Classifier Pro. Pygame ou C são possibilidades para tornar um conceito observável; não constituem uma sequência obrigatória de implementação, exigência da ementa oficial ou catálogo de aplicações prontas.

- **Classificação (ELT574, semana 05 e seção 10 da Udemy):** inserir pontos rotulados à mão em um plano e mostrar a fronteira de decisão que a rede aprendeu. Começar com pontos separáveis por uma reta, depois testar um círculo ou XOR. Referência visual: [Neural Network Playground](https://playground.tensorflow.org/).
- **Otimização (semana 06):** comparar, por exemplo, SGD e Adam no mesmo problema, mantendo os dados e a inicialização fixos. Mudar um controle por vez e comparar a curva de perda.
- **Reforço (ELT574 e seção 23 da Udemy):** começar com uma grade em que o agente aprende a chegar a um objetivo. Mudar a recompensa e observar o comportamento. Uma versão em simulador 3D, como um drone virtual pousando, é uma extensão opcional, sem depender de hardware físico.

**O que os exemplos têm em comum:** usar a simulação como bancada digital. Um pêndulo simulado permite observar a física ao variar parâmetros, mesmo sem agente aprendendo. Um drone virtual ou braço robótico virtual pode acrescentar um problema de reforço: por exemplo, pousar num alvo ou alcançar um ponto sob uma regra de recompensa. O objetivo é enxergar a diferença entre a física do ambiente e o comportamento que o agente aprende, sem depender de construir a máquina real.

Ao fazer um laboratório, procure mostrar uma mudança observável e terminar com uma explicação de cabeça: o que mudou, por quê e o que o teste não prova.
