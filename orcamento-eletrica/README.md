# Orçamentos RXR — Rafael Xavier Eletricista

App para celular (PWA) para cadastrar clientes, montar orçamentos de serviços elétricos e gerar o PDF no layout da planilha `ORÇAMENTO.xlsx`, com as cores do logotipo (azul-marinho `#002B48` e laranja `#FF6B00`).

## O que faz

- **Clientes**: nome, telefone, e-mail, CPF/CNPJ, endereço, CEP, bairro, cidade e UF.
- **Tabela de serviços**: os 52 serviços da `TABELA DE PREÇOS.xlsx`, com preço sem e com passagem de cabos. Dá para editar, incluir e excluir.
  - Com passagem de cabos: +50% (já calculado na tabela original).
  - Acima de 3 peças: −20% no valor unitário (automático ao mudar a quantidade).
  - Reajuste geral (%) para atualizar a tabela inteira de uma vez.
- **Cobrança por hora**: valor da hora = (salário desejado + custos fixos) ÷ horas no mês, com impostos opcionais.
  Com R$ 10.000,00 e 240 h/mês: **R$ 41,67/h**.
- **Deslocamento**: km ida e volta × R$ 0,48/km e, se quiser, o tempo de deslocamento pelo valor da hora.
- **Orçamento**: número automático, emissão, validade, situação (rascunho, enviado, aprovado, recusado), itens da tabela, por hora ou avulsos/materiais, desconto (R$ ou %), acréscimo e observações.
- **PDF**: compartilha direto (WhatsApp, e-mail) ou salva no aparelho.
- **Cópia de segurança** em arquivo JSON, em Ajustes.

## Instalar no celular

O app precisa estar publicado num endereço `https`. Com o GitHub Pages:

1. No GitHub, abra o repositório → **Settings → Pages**.
2. Em *Source*, escolha *Deploy from a branch*, a branch com este código e a pasta `/ (root)`. Salve.
3. Abra `https://<seu-usuario>.github.io/<repositorio>/orcamento-eletrica/` no celular.
4. **Android (Chrome)**: menu ⋮ → *Instalar app* / *Adicionar à tela inicial*.
   **iPhone (Safari)**: botão compartilhar → *Adicionar à Tela de Início*.

Depois de aberto uma vez, funciona sem internet. Os dados ficam no próprio celular: faça cópias de segurança de vez em quando.

Para testar no computador: `python3 -m http.server 8080` dentro desta pasta e abra `http://localhost:8080`.
