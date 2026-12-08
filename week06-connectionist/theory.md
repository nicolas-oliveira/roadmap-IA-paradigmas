# Gradientes e otimizadores sem trocar o problema

Muitos fatores pequenos na cadeia reduzem o gradiente que chega às primeiras camadas. SGD usa diretamente o gradiente; Adam adapta a escala com médias de primeira e segunda ordem. Não compare a taxa ótima de um com a taxa escolhida ao acaso do outro.

## Antes de rodar

Observe o efeito da profundidade numa cadeia escalar e compare SGD e Adam numa função com curvaturas desiguais. Escolha o que pretende medir e anote sua previsão antes de ver os resultados.

## Como concluir

Relate a razão entre gradientes e compare perdas sob o mesmo número de avaliações. O quadrático não é uma rede treinada.

**Extensão:** Após o piloto, repita em PyTorch ou TensorFlow com a mesma arquitetura e divisões. Varra taxas em validação, não no teste.

**Ponte com a pós:** [ELT575](../ufv/ELT575.md). A conexão indica onde aprofundar o assunto, não que este laboratório tenha sido uma atividade oficial da UFV.
