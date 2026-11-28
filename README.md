# Cartões digitais da Cuesta Prime Brokers

O conteúdo estático está em `dist/`.

- `/` abre o cartão institucional da Cuesta.
- `/christiane-jacomossi/` abre o cartão da Christiane Jacomossi.
- `/claudia-lofredo/` abre o cartão da Cláudia Lofredo.
- `/silvana-dos-santos/` abre o cartão da Silvana dos Santos.

## Visualizar localmente

Na raiz do repositório, execute `python3 -m http.server 8000 --directory dist` e abra [http://localhost:8000](http://localhost:8000).

## Deploy na Vercel

1. Na Vercel, escolha **Add New → Project** e importe o repositório do GitHub.
2. Use a raiz do repositório como **Root Directory** e selecione **Other** como **Framework Preset**.
3. Confirme a configuração do `vercel.json`: diretório de saída **dist**, sem comandos de instalação ou build. O site é estático e dispensa variáveis de ambiente.
4. Clique em **Deploy** e confirme que a branch de produção nas configurações do projeto é `main`.
