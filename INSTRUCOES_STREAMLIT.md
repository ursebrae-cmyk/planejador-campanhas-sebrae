# Publicar no Streamlit Community Cloud

1. No GitHub, crie um repositório privado ou utilize o existente.
2. Envie `app.py` e `requirements.txt` para a raiz do repositório.
3. Acesse https://share.streamlit.io e entre com GitHub.
4. Clique em **Create app** / **New app** e selecione repositório e branch `main`.
5. Em **Main file path**, informe `app.py`.
6. Em **Advanced settings > Secrets**, adicione:

```toml
GEMINI_API_KEY = "SUA_CHAVE_AQUI"
GEMINI_MODEL = "gemini-2.5-flash"
```

7. Clique em **Deploy**. Nunca coloque a chave no GitHub.

## Limitações
- A cota gratuita do Gemini e a hospedagem gratuita podem variar e não garantem atendimento público contínuo.
- Este protótipo é uma aplicação Streamlit independente, não uma incorporação direta ao Calendário Promocional.
- Antes do uso institucional, obter autorização, validar LGPD, marca, catálogo, proteção contra abuso e controle de custos.
