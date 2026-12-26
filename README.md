# Sistema de Assistência Técnica de Celular (projeto em grupo)

Programa em Python que apoia uma assistência técnica de celulares na abertura de ordens de serviço, no cálculo de orçamentos e no fechamento do dia. Trabalho acadêmico desenvolvido em grupo na Unisa (Análise e Desenvolvimento de Sistemas).

## Funcionalidades

- Abertura de ordens de serviço.
- Aplicação do preço do conserto.
- Acréscimo por urgência.
- Regras de parcelamento.
- Relatório de fechamento do dia.

## Minha participação

Este é um projeto em grupo, e eu não fiz tudo sozinho.

- Configurações iniciais (marcadas no código como "CONFIGURACOES INICIAIS / GUSTAVO"): dicionário com os valores dos serviços, lista de respostas válidas, e as listas e contadores que guardam o que o usuário digita (ordens de serviço, parcelamento, quantidade de trocas de tela, bateria, conector, software e ordens urgentes) até ele encerrar o dia.
- Loop principal do programa (marcado no código como "LOOP PRINCIPAL / GUSTAVO"): menu com as opções "Abrir OS" e "Encerrar o dia", que se repete até o usuário encerrar, com validação da opção digitada.
- Ideias e sugestões em outras partes do programa.

As demais partes foram desenvolvidas por outros integrantes do grupo: Jonathan, Samuel, Edith e Alice.

## Avaliação

O programa foi avaliado com base em normas de qualidade de software:

- Testes funcionais com 48 combinações de orçamento, todas corretas.
- 200 medições de tempo, com cerca de 14 microssegundos por ordem.
- Crescimento linear do tempo total até 10 mil ordens.

## O que ficou de fora e limitações

- O programa encerra com erro quando o usuário digita letras em campos numéricos. A melhoria recomendada é validar as entradas.

## Como executar

1. Tenha o Python 3 instalado.
2. No terminal, dentro da pasta do projeto, execute: `python assistencia.py`

## Tecnologias

- Python

## Contato

- LinkedIn: linkedin.com/in/gustavodelimamaximo
- E-mail: maximogustavo47@gmail.com
