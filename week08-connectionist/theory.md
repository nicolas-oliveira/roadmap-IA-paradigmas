# Atenção e embeddings sem misturar os papéis

Consulta e chave determinam o peso; valores carregam o conteúdo a combinar. Embeddings são vetores, não provas de equivalência semântica. Sem sinal de posição, permutar chaves e valores do mesmo jeito não altera a atenção de uma consulta fixa.

## Antes de rodar

Implemente uma cabeça de atenção com vetores pequenos, permute os pares e depois altere uma chave com um sinal posicional ilustrativo. Escolha o que pretende medir e anote sua previsão antes de ver os resultados.

## Como concluir

Mostre os pesos, confira a invariância à permutação conjunta e explique por que o exemplo posicional não é uma implementação completa de Transformer.

**Extensão:** Compare embeddings de sentenças com pares que têm vocabulário parecido e sentidos diferentes. Registre os contraexemplos.

**Ponte com a pós:** [ELT575](../ufv/ELT575.md). A conexão indica onde aprofundar o assunto, não que este laboratório tenha sido uma atividade oficial da UFV.
