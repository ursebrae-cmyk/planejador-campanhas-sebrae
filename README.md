# Planejador de Campanhas Público

Protótipo independente para hospedagem pública. Não é uma exportação do agente Copilot nem usa suas Skills internas.

## Executar
1. Instale Node.js 18 ou superior.
2. Copie `index.html` para uma pasta chamada `public` ao lado de `server.js`.
3. Execute `npm install`.
4. Configure a variável de ambiente `OPENAI_API_KEY` no servidor (nunca no HTML).
5. Execute `npm start` e abra http://localhost:3000.

## Publicar
Hospede como serviço Node.js em um provedor que suporte variáveis de ambiente e HTTPS. Configure `OPENAI_API_KEY` e opcionalmente `OPENAI_MODEL`. Publique o repositório sem arquivos `.env`.

## Antes de abrir ao público
- Implementar limite de requisições por IP/usuário, CAPTCHA ou proteção antiabuso, cotas de custo e monitoramento.
- Definir política de privacidade, retenção e tratamento de dados conforme LGPD.
- Validar com a equipe Sebrae/ES o uso da marca, links e catálogo de produtos.
- Integrar catálogo atualizado da Loja e validar URLs, preços e disponibilidade.
- Testar respostas, acessibilidade e segurança antes de produção.

O backend utiliza a API OpenAI, com cobrança e credenciais próprias. Não utiliza automaticamente o Copilot Studio ou o agente já criado.
