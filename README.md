# Previsão de faturamento

Tela em que os gestores informam a previsão mensal por OS. Ela abre dentro do painel de faturamento, no BI Explorer.

| Arquivo | Para que serve |
|---|---|
| `index.html` | A tela de previsão |
| `entrar.html` | O login com a conta Microsoft, que gera o código de entrada |

**Como funciona:** a tela chama um fluxo do Power Automate, que confere a sessão, lê e grava nas listas do SharePoint. O acesso segue o e-mail do gestor na CTT.

**Regras deste repositório**
- Ele é público, porque o GitHub Pages precisa disso. Não coloque aqui dados, endereços de fluxo, chaves ou senhas. O endereço do fluxo chega pela medida do Power BI.
- Não ligue runners próprios a este repositório. Em repositório público, um pull request de fora poderia rodar código na máquina do runner.

**Para ver a tela sem login:** abra `index.html?demo`. Os dados são inventados e nada é gravado.

## Se o fluxo for refeito

O `entrar.html` só aceita o endereço do fluxo atual, comparado por um resumo SHA-256 (constante `FLUXO`). Se o fluxo do Power Automate ganhar outro endereço, atualize essa constante. O endereço em si nunca entra neste repositório.
