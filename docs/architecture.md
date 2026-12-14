# Arquitetura em linhas gerais

O desenho tem quatro camadas, cada uma trocável sem mexer nas outras.

1. **Modelos.** O Ollama baixa e serve modelos de linguagem no próprio computador. O tamanho que cabe depende da memória disponível.
2. **Gateway.** O LiteLLM expõe uma interface única, compatível com a da OpenAI. Quem consome fala sempre com o gateway; trocar de modelo é mudar a configuração dele.
3. **Ferramentas.** Servidores MCP oferecem ações ao modelo (consultar arquivos, buscar, calcular). Cada ferramenta declara o que faz e o que precisa; o que muda dados pede confirmação da pessoa.
4. **Memória de documentos.** Os documentos são divididos em trechos e guardados no Qdrant com seus vetores. Na pergunta, os trechos mais parecidos vão ao modelo como contexto.

## Princípios

1. O que é seu fica no seu computador por padrão.
2. Segredos vêm de variáveis de ambiente, nunca do código.
3. Cada camada pode ser trocada por outra equivalente.
4. O modelo propõe; a pessoa decide o que altera dados.
