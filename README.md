# DILC-MERCADOS MVP 0.2

Aplicação estática com armazenamento local (localStorage) e função serverless da Vercel para extração multimodal de ofertas de encartes PDF/imagem usando a API OpenAI.

## Publicação
1. Envie esta pasta para um repositório GitHub.
2. Importe o repositório na Vercel.
3. Configure a variável de ambiente `OPENAI_API_KEY` (obrigatória e nunca incluída no código).
4. Opcional: configure `OPENAI_MODEL` (default `gpt-4.1-mini`).
5. Deploy.

## Extrair encartes
Na seção Encartes & extração, escolha um PDF ou imagem, informe o supermercado e validade (opcional), e clique em Analisar encarte com IA. A API retornará uma lista estruturada de ofertas para revisão. Edite e desmarque produtos antes de importar.

Formatos: PDF, JPEG, PNG e WebP. Limite configurado: cerca de 20 MB.

## Armazenamento
Ofertas, lista e configurações continuam no `localStorage` do navegador. A função de IA não grava dados no servidor. Faça backups JSON pelo módulo Dados JSON. A chave OpenAI permanece no ambiente Vercel server-side.

## Limitações
- A extração visual pode errar; confira preços, tamanho, marca, condições e validade.
- Este MVP não persiste os encartes originais nem o resultado da revisão em nuvem.
- Os arquivos são enviados para processamento pela API OpenAI.
