# Controlador de Bolso

O Claude como seu controlador financeiro pessoal. Ele lê banco e cartão pelo Open Finance (só leitura), organiza os gastos em grupos, mostra DRE e fluxo de caixa com previsão de 30 dias e conta o que mais pesou no dia.

Projeto pessoal, para uso pessoal. Versão inicial (dezembro de 2026), ainda em validação: use por sua conta e risco e confira os números com o seu banco.

## Como instalar

Copie um dos prompts abaixo e cole numa conversa nova no Claude.

### Versão app no computador (4 passos)

Os dados ficam em arquivos no seu computador. O painel se atualiza com o app aberto.

```
Quero instalar o Controlador de Bolso, meu controle financeiro pessoal no Claude (versão app no computador).

1. Com a ferramenta de código, baixe este arquivo exatamente como está, sem resumir:
https://raw.githubusercontent.com/clayton-rossi/controlador-de-bolso/1a0a45a3289a09dac905493a808da0008c672af4/app.md
2. Leia o arquivo baixado do disco e siga as instruções dele comigo, um passo por mensagem.

Se não conseguir baixar o arquivo com código, pare e me avise. Não adivinhe o conteúdo.
```

### Versão Supabase (5 passos)

Os dados ficam num banco de dados seu, na nuvem, e o painel se atualiza sozinho duas vezes por dia. Antes de começar, crie uma conta em supabase.com e ligue o conector do Supabase no Claude.

```
Quero instalar o Controlador de Bolso, meu controle financeiro pessoal no Claude (versão Supabase). Se eu ainda não tiver conta no Supabase ou o conector do Supabase ligado no Claude, me oriente antes de começar.

1. Com a ferramenta de código, baixe este arquivo exatamente como está, sem resumir:
https://raw.githubusercontent.com/clayton-rossi/controlador-de-bolso/1a0a45a3289a09dac905493a808da0008c672af4/supabase.md
2. Leia o arquivo baixado do disco e siga as instruções dele comigo, um passo por mensagem.

Se não conseguir baixar o arquivo com código, pare e me avise. Não adivinhe o conteúdo.
```

## Se o Claude não conseguir baixar o arquivo

Baixe `app.md` ou `supabase.md` deste repositório, anexe numa conversa nova e escreva: "Siga as instruções deste arquivo."

## Segurança

- A ligação com o banco é só de leitura: nada movimenta dinheiro.
- As chaves de acesso ficam com você. Nunca cole chaves numa conversa.
- Os links dos prompts apontam para uma versão fixa dos arquivos, e cada arquivo embutido tem conferência de integridade (sha256).
- O Meu Pluggy é para pessoa física, não para conta de empresa.

## O que precisa

- Uma conta no Claude com ferramenta de código. Feito para os planos pagos: a versão Supabase, o aviso diário automático e os dados guardados no painel dependem de recursos pagos.
- O aplicativo do seu banco no celular, para autorizar a leitura.
