# Astarojna OS — distribuição

Este repositório existe **só para distribuir o aplicativo**: instaladores e o arquivo de
atualização que o Astarojna OS consulta.

**O código-fonte não está aqui.** O Astarojna OS é proprietário — este repositório é
público apenas porque o mecanismo de atualização automática precisa baixar os arquivos sem
pedir login a quem usa o app.

## Baixar

A versão mais recente está em [Releases](../../releases/latest).

## Atualização automática

O app verifica sozinho se há versão nova. Cada instalador é **assinado
criptograficamente** — o app recusa qualquer arquivo cuja assinatura não bata com a chave
pública embutida nele. Na prática: mesmo que alguém consiga substituir um arquivo aqui, o
seu app não instala.

## Sobre o projeto

O Astarojna OS é uma camada que entende o que existe dentro de um software e responde
"onde eu parei?" e "se eu mudar isto, o que quebra?".

Feito por [Gilberto Ehlke](https://github.com/gilehlke) — Astarojna Studios.
