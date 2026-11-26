[README.md](https://github.com/user-attachments/files/35468113/README.md)
# Proposly-App
Application for creating proposals and services.
# Proposly — aplicativo interno

Aplicativo offline Electron + React + TypeScript + SQLite. Atualiza a interface para o tema escuro integral aprovado, fonte Montserrat e textos de interface mais legíveis e o logo grafite com monograma branco e dashboard remodelado: quatro indicadores, tabela com busca/filtro e gráfico de rosca. A situação “Em análise” pode ser selecionada e aparece nos totais. A prévia do documento permanece clara.

## Uso no Windows
Extraia **toda** a pasta do ZIP Windows e abra `Proposly.exe`. Mantenha os arquivos e subpastas ao lado do executável. Não exige Node.js, conta ou instalação de dependências no computador do usuário.
Os dados ficam no perfil do usuário do Windows, na pasta de dados do aplicativo, e não ao lado do executável. Levar apenas a pasta do app para outro computador não transfere os dados: utilize Backup e restauração.

## Funcionalidades
- Dashboard com indicadores derivados das propostas salvas.
- Cadastro, edição, busca e exclusão de clientes e serviços.
- Editor de propostas com cliente, serviços do catálogo ou itens manuais, quantidade, preços em centavos, desconto, validade, apresentação, escopo, cronograma, pagamento e observações.
- Edição, duplicação, busca, filtro e exclusão de documentos.
- Geração de contrato a partir de proposta, com textos e campos de assinatura. Os textos contratuais são preenchidos pelo usuário; não há assinatura eletrônica integrada.
- Dois modelos iniciais e salvamento de textos como novos modelos.
- Dados da empresa usados nos documentos.
- PDF pelo botão PDF / imprimir: no desktop abre a caixa para salvar PDF; no navegador usa a impressão do navegador.
- Backup completo em JSON e restauração. Uma cópia anterior é exportada antes de restaurar. SQLite usa transação para restaurar catálogo e documentos juntos.
- Migração das propostas da versão 0.1 no primeiro carregamento da versão 0.2.

## Desenvolvimento
Node.js 24 recomendado.

```sh
npm ci
npm run dev
npm run build
npm run desktop
node tests/persistence.cjs
npx electron-builder --win --dir
```

`npm run dist:win` tenta gerar um executável único; o pacote entregue usa a pasta executável completa compactada, sem instalador.

## Verificação e limites
Compilação TypeScript/Vite validada. Teste automatizado de SQLite: criação, proteção de cliente vinculado, gravação, reabertura, restauração e rollback em falha. Fluxos de criação de proposta, cálculo com centavos/desconto, persistência após recarga, conversão para contrato e edição de cliente conferidos na prévia do navegador.
O executável Windows foi empacotado em Linux. A abertura nativa no Windows e a saída PDF nativa ainda precisam de validação nesse sistema. A nova camada visual foi compilada para o app inteiro. A abertura nativa no Windows e a saída PDF nativa ainda precisam ser validadas nesse sistema.
Não inclui sincronização em nuvem, envio de documentos, assinatura eletrônica, editor livre de páginas, anexos ou personalização de logo da empresa. Os modelos organizam os textos em seções fixas.
