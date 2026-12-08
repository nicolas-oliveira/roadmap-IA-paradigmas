# É possível evoluir os pesos de uma rede?

A evolução de pesos não usa os gradientes do modelo. Evoluir a topologia é outra tarefa: o experimento fixa as conexões e otimiza apenas pesos. NEAT entra como extensão, não como rótulo desta prática.

## Antes de rodar

Use um conjunto XOR pequeno para selecionar e perturbar os pesos de uma rede tanh. Avalie num conjunto separado e compare com a semana 5. Escolha o que pretende medir e anote sua previsão antes de ver os resultados.

## Como concluir

Declare o número de avaliações, dimensões que evoluíram e a diferença entre acurácia e erro quadrático.

**Extensão:** Compare com backprop usando os mesmos dados, a mesma arquitetura e um orçamento reportado de tempo ou avaliações, sem afirmar equivalência entre épocas e mutações.

**Ponte com a pós:** [ELT575](../ufv/ELT575.md). A conexão indica onde aprofundar o assunto, não que este laboratório tenha sido uma atividade oficial da UFV.
