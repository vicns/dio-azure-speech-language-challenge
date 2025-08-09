# dio-azure-speech-language-challenge
Desafio do Bootcamp DIO com Azure Speech e Language Studio

## Descrição

Este projeto foi desenvolvido como parte do desafio do bootcamp da Digital Innovation One (DIO), com o objetivo de praticar e aprofundar o uso das ferramentas Azure Speech Studio e Language Studio. O foco foi a análise de fala e processamento de linguagem natural, explorando soluções baseadas em inteligência artificial voltadas para voz e linguagem.

Neste repositório, estão documentadas todas as etapas realizadas, anotações técnicas e insights adquiridos durante a prática, facilitando o estudo e futuras implementações.

## Objetivos

- Aplicar conceitos de inteligência artificial em análise de fala e linguagem natural.
- Documentar o processo técnico de forma clara e organizada.
- Utilizar o GitHub como plataforma para compartilhamento e organização da documentação.
  
## Passo a Passo da Execução

1. **Configuração do Azure Speech Studio**
   - Criado recurso no portal Azure para Speech Services.
   - Configurada chave de API e endpoint para acesso.
   - Realizados testes de reconhecimento de fala usando o painel do Speech Studio.

2. **Exploração do Azure Language Studio**
   - Utilizado para análise de texto com foco em compreensão de linguagem natural.
   - Testadas funcionalidades como análise de sentimento, extração de entidades e classificação de texto.

3. **Integração e testes práticos**
   - Realizadas chamadas de API para enviar áudio/texto e receber análises.
   - Documentados os comandos, parâmetros usados e exemplos de respostas.

4. **Anotações e aprendizados**
   - Documentado no repositório os conceitos principais, dificuldades encontradas e como foram resolvidas.

## Links Úteis

- [Azure Speech Studio Documentation](https://learn.microsoft.com/azure/cognitive-services/speech-service/)
- [Azure Language Studio Documentation](https://learn.microsoft.com/azure/cognitive-services/language-service/)
- [GitHub Markdown Guide](https://guides.github.com/features/mastering-markdown/)
- [GitHub Docs](https://docs.github.com/)

## Como Executar / Testar

Para executar os testes de análise de fala e linguagem natural, utilize os recursos do Azure configurados neste projeto. Você pode usar os painéis online ou fazer chamadas via API conforme exemplos a seguir:

```bash
curl -X POST "https://<your-endpoint>.cognitiveservices.azure.com/speech-to-text/v3.0/transcriptions" \
-H "Ocp-Apim-Subscription-Key: <your-key>" \
-H "Content-Type: application/json" \
-d '{
  "contentUrls": ["<audio-url>"],
  "properties": {
    "diarizationEnabled": false
  },
  "locale": "en-US",
  "displayName": "Transcription Example"
}'
