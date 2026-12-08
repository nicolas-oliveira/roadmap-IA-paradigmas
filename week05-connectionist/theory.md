# O que a camada oculta consegue aprender?

Uma fronteira linear não separa XOR. A camada oculta transforma a representação, e a retropropagação usa a regra da cadeia para ajustar os pesos. Mudar a largura não resolve por si só problemas de dados ou de otimização.

## Antes de rodar

Rode o XOR contínuo com baseline linear e redes tanh de 2, 4 e 8 neurônios. O treino fica fixo e as avaliações usam dados à parte. Escolha o que pretende medir e anote sua previsão antes de ver os resultados.

## Como concluir

Diferencie o ganho da não linearidade do efeito de aumentar neurônios. Mostre pelo menos uma métrica fora do treino.

**Extensão:** Troque a largura ou a taxa de aprendizado, uma alteração por vez. Implemente a versão NumPy só depois de entender os cálculos.

**Ponte com a pós:** [ELT574](../ufv/ELT574.md). A conexão indica onde aprofundar o assunto, não que este laboratório tenha sido uma atividade oficial da UFV.
