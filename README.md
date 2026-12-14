# heimdall-ai

Esqueleto aberto de um assistente de IA que roda em casa, no seu próprio computador, sem depender de serviços de terceiros para o que é do dia a dia. É o ponto de partida para quem quer montar algo parecido e acompanhar a ideia.

Mantido pela organização StudioLibre. Este repositório é público e leva só a ideia geral e código de uso comum: nada de planos, regras de negócio ou dados pessoais.

## A ideia

1. Modelos de linguagem locais, servidos pelo Ollama.
2. Um gateway único na frente dos modelos (LiteLLM), para trocar de modelo sem mudar o resto.
3. Ferramentas que o modelo pode chamar, pelo protocolo MCP.
4. Busca em documentos próprios, com um banco de vetores (Qdrant), para o modelo responder com base no que você guardou.
5. Tudo configurado por variáveis de ambiente, com segredos fora do código.

Leia `docs/architecture.md` para ver como as peças se encaixam.

## Estado

Esqueleto inicial. Ainda não há instalador nem receita pronta de execução; ela entra aos poucos, em commits pequenos, sempre com testes.

## Licença

Apache License 2.0. O texto completo está em `LICENSE`.

## Como contribuir

Abra uma issue em português com o que você quer resolver. Mudanças pequenas e testadas são bem-vindas. Leia `CLAUDE.md` para as regras do repositório.
