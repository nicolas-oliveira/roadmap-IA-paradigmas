# Suplemento: LLMs, recuperação e sistemas multiagentes

[Voltar ao roteiro](README.md)

A apostila consolidada tem um suplemento de IA generativa nas pp. 294–342. Este roteiro não o transforma em uma nova disciplina. Use depois dos fundamentos para comparar arquiteturas com testes, em vez de só assistir a demos.

1. **Prompt e avaliação:** defina critérios de saída, monte exemplos de teste e registre erros. Não trate uma justificativa bem escrita como prova de raciocínio correto.
2. **Ferramentas:** dê ao assistente duas funções locais e inofensivas. Teste se distingue chamar uma função de apenas dizer que chamou. Sem ação externa autônoma.
3. **RAG:** indexe textos públicos ou sintéticos, compare com a resposta sem recuperação e verifique se as fontes de fato sustentam as respostas. Inclua perguntas sem resposta no acervo.
4. **Multiagentes:** compare execução individual e papéis separados na mesma tarefa. Meça acertos, tempo e custo. Só use papéis adicionais se o ganho aparecer no teste.

**Entrega:** uma tabela com baseline, condições fixas, resultados e um exemplo de falha de cada arquitetura.
