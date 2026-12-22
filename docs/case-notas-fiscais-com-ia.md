# Como usei o Gemini para agilizar a entrada de notas fiscais

**Status:** protótipo testado no almoxarifado, sem implantação definitiva.

## O problema

Na entrada de uma nota fiscal, era preciso localizar os dados do fornecedor, o número do documento, o valor e os itens e transferi-los para o formulário. Quis testar se a IA poderia preencher um rascunho, deixando a decisão de salvar com a pessoa que confere a nota.

## O que implementei

1. Ao anexar o documento, o Gemini identifica o tipo e extrai os campos para uma resposta estruturada.
2. A interface usa essa resposta para preencher os campos de edição.
3. A pessoa compara os dados com a nota original, corrige o que for necessário e só então salva.

Minha contribuição foi definir os campos a extrair, o formato da resposta e o tratamento de dados ausentes. A prioridade era deixar a conferência mais simples, não tirar a pessoa do processo.

## Exemplo ilustrativo com dados fictícios

Uma nota de teste de **Fornecedor Exemplo** (ref. **DEMO-042**) indica 12 caixas de etiquetas a R$ 18,50 cada, totalizando R$ 222,00. Abaixo, uma **simulação** de resposta parcial no formato usado pelo projeto. Não é uma saída capturada do modelo.

```json
{
  "fileType": "INVOICE",
  "docRef": "DEMO-042",
  "supplierName": "Fornecedor Exemplo",
  "amount": 222.00,
  "items": [
    {
      "description": "Caixa de etiquetas",
      "quantity": 12,
      "unitPrice": 18.50,
      "totalPrice": 222.00
    }
  ]
}
```

**O que conferir:** referência, fornecedor, quantidades e valores. Se o Gemini não retornar uma data válida, o protótipo pode manter uma data padrão no formulário. Por isso, a pessoa precisa comparar esse campo com a nota original e corrigi-lo antes de salvar. Sinalizar explicitamente campos não extraídos é uma melhoria a validar. Se o total divergir, a pessoa confere a nota e corrige o rascunho antes de confirmar.

## Resultado observado

No teste no almoxarifado, o tempo por nota ficou em **cerca de 2 minutos**, ante **10 a 20 minutos** no processo manual. É uma observação do teste, sem medição formal de taxa de acerto ou ganho em produção.

Para validar o ganho com mais confiança, o próximo passo seria cronometrar a entrada, da abertura do documento até o registro conferido, em um conjunto de notas fictícias com formatos variados. Além do tempo, eu registraria os campos que exigiram correção.

## Onde ver no código

- [Serviço de extração e esquema da resposta do Gemini](../services/aiService.ts)
- [Tela de upload e conferência](../components/UploadModal.tsx)

Use apenas documentos fictícios em demonstrações. Este case não inclui notas fiscais reais nem dados de fornecedores.
