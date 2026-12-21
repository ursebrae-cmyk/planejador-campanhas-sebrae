# Integração na página Calendário Promocional Sebrae/ES

Página-alvo: https://cliente.sebraees.com.br/calendario-promocional

## Arquitetura recomendada
- Inserir o conteúdo de `widget-calendario.html` em um bloco HTML da página, sujeito à aprovação e às regras do CMS.
- Hospedar o backend Node.js (`server.js`) em HTTPS, em domínio autorizado.
- Preferencialmente publicar o endpoint `/api/planejar` no mesmo domínio via proxy reverso. Caso seja outro domínio, configurar CORS com origem explícita e controles de segurança.
- No widget, substituir `/api/planejar` pelo endereço HTTPS aprovado se necessário.
- A seleção de data na página não é capturada automaticamente: para integração com os elementos atuais, a equipe do portal precisa mapear os eventos e seletores reais e preencher o campo `campanha-data`.
- Antes de produção: limitar requisições, impor orçamento de API, adicionar antiabuso, política de privacidade, logs sem dados sensíveis, monitoramento e catálogo atualizado da Loja Sebrae/ES.

## Teste
1. Iniciar backend conforme README.md.
2. Hospedar widget no mesmo domínio do backend ou configurar proxy.
3. Informar segmento, data e objetivo; verificar resposta.
4. Validar em dispositivos móveis, acessibilidade e links da Loja.

**Atenção:** este pacote não altera a página existente automaticamente. A publicação depende de acesso autorizado ao CMS/servidor e aprovação institucional.
