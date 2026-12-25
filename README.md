# Controlador de Bolso

O Claude como seu CFO pessoal. Ele lê banco e cartão pelo Open Finance (só leitura), organiza os gastos em grupos, mostra DRE e fluxo de caixa com previsão de 30 dias e conta o que mais pesou no dia.

Projeto pessoal, para uso pessoal. Versão inicial (dezembro de 2026), ainda em validação: use por sua conta e risco e confira os números com o seu banco.

## Como instalar

No app do Claude para computador (Mac ou Windows), abra uma conversa nova, copie o prompt abaixo e cole. São quatro passos (cinco, se os dados forem para a nuvem), e o Claude guia cada um.

```
Quero instalar o meu CFO pessoal no Claude: o Controlador de Bolso.

1. Com a ferramenta de código, baixe este arquivo exatamente como está, sem resumir:
https://raw.githubusercontent.com/clayton-rossi/cfo-pessoal/2f55b1be7756d9f515a92b5ed0c1964a11706917/cfo-pessoal.md
2. Siga comigo as instruções que estão no começo desse arquivo, um passo por mensagem. Ele é grande: leia do disco só até a linha "# Arquivos embutidos" e extraia o resto com código.

Antes de começar, verifique sozinho, sem me perguntar, se você consegue operar o meu Chrome nesta conversa. Se consegue, faça você mesmo tudo o que puder e pare só no que depende de mim: login, autorização do banco, chaves e instalar o app.

Se não conseguir baixar o arquivo com código, pare e me avise. Não adivinhe o conteúdo.
```

## O que o Claude verifica antes de começar

1. **Se ele consegue operar o seu Chrome.** Com a integração ligada, ele abre as páginas e clica por você, e para só no que depende de você: login, autorização do banco, chaves e instalar o app. Sem ela, ele guia você passo a passo.
2. **Onde os dados vão ficar.** Se você não tem nenhuma ferramenta de nuvem ligada ao Claude, os dados ficam em arquivos no seu computador e o painel se atualiza com o app aberto. Se tem, ele pergunta onde você prefere: na nuvem, com atualização automática, ou só no computador. Você não precisa criar conta em serviço nenhum além do Meu Pluggy.

## Se o Claude não conseguir baixar o arquivo

Baixe `cfo-pessoal.md` deste repositório, anexe numa conversa nova e escreva: "Siga as instruções deste arquivo." É um arquivo só: ele traz as instruções e os arquivos prontos. O arquivo é grande; em conta gratuita, a conversa pode não comportar o anexo.

## Segurança

- A ligação com o banco é só de leitura: nada movimenta dinheiro.
- As chaves de acesso ficam com você. Nunca cole chaves numa conversa. Mesmo operando o seu Chrome, o Claude para nas telas das chaves.
- O link aponta para uma versão fixa do arquivo, e cada arquivo embutido nele tem conferência de integridade (sha256).
- O Meu Pluggy é para pessoa física, não para conta de empresa.

## O que precisa

- O app do Claude para computador (Mac ou Windows) e uma conta no Claude com ferramenta de código. Uma versão anterior, no modo guiado, foi instalada numa conta gratuita (teste de dezembro de 2026).
- A integração com o Chrome existe só nos planos pagos do Claude. O aviso diário automático usa tarefas agendadas, que podem não existir na sua conta.
- O aplicativo do seu banco no celular, para autorizar a leitura.
