# Gestão de Suprimentos

Protótipo para acompanhar pedidos de compra, fornecedores e movimentações de estoque. A proposta é reunir informações que costumam ficar em planilhas e documentos separados, facilitando a conferência de pedidos e o acompanhamento de pendências. O projeto não foi implantado em definitivo.

## Case: entrada de notas fiscais com IA

Veja [como o Gemini preenche um rascunho e o que a pessoa confere antes de salvar](docs/case-notas-fiscais-com-ia.md), com um exemplo fictício e o resultado observado no teste.

## O que o projeto mostra

- Painel de acompanhamento de pedidos, com busca e filtros.
- Área de fornecedores e painel de estoque.
- Fluxo de upload para diferentes tipos de documentos, incluindo notas fiscais.

O código da interface está em [`App.tsx`](./App.tsx) e o fluxo de upload, em [`components/UploadModal.tsx`](./components/UploadModal.tsx). O projeto usa React, TypeScript, Vite e Chart.js.

## Como iniciar localmente

```bash
git clone https://github.com/eupedrodiogo/Gestao-de-Suprimentos.git
cd Gestao-de-Suprimentos
npm ci
npm run dev
```

O Vite usa a porta 3000 por padrão neste projeto. O protótipo foi configurado para injetar a chave do Gemini no código do navegador. **Não coloque uma chave real nesse fluxo nem publique uma versão com chave embutida.** Para habilitar a integração em uma demonstração pública, a chamada ao modelo precisa passar pelo servidor. Use apenas documentos fictícios em testes.

[Portfólio de Pedro Diogo](https://pedrodiogo.com.br/portfolio)
