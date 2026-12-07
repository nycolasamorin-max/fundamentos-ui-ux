# VeloxAuto Marketplace (Vite + HTML + CSS + JS + db.json)

## Estrutura do Pacote
- `index.html`: Catálogo principal com leitura dinâmica do `db.json` e editor integrado (imagem, preço, descrição/versão, local, características, marca e modelo).
- `login.html`: Tela de login e cadastro de usuários sincronizada com `db.json`.
- `db.json`: Banco de dados JSON com usuários, veículos e propostas.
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
