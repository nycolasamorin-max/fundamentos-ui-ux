# VeloxAuto Marketplace (Vite + HTML + CSS + JS + db.json)

## Estrutura do Pacote
- `entrada.html`: Tela de entrada (showroom inicial) com telemetria ao vivo, destaque do estoque, atalhos diretos por carroceria e acesso rápido ao catálogo e ao login.
- `index.html`: Catálogo principal com 40 anúncios, filtros avançados, galeria de 4 fotos por veículo, simulador FIPE e editor sincronizado com `db.json`.
- `login.html`: Tela de login e cadastro de usuários sincronizada com `db.json`.
- `db.json`: Banco de dados JSON com usuários, 40 veículos (Sedans, Hatches, SUVs e Camionetes) e propostas.
- `package.json`: Configuração pronta com `vite` e `json-server`.

## Como executar
1. Instale as dependências:
   ```bash
   npm install
   ```
2. Em um terminal, inicie a API (`json-server`):
   ```bash
   npm run api
   ```
3. Em outro terminal, inicie o servidor frontend (`vite`):
   ```bash
   npm run dev
   ```
4. Acesse `http://localhost:5173/entrada.html` para abrir pela Tela de Entrada ou `http://localhost:5173/` para ir direto ao catálogo.
