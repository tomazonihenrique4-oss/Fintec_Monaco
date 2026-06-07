# Mônaco - Nova Operação de Investimento

Fiz essa tela pra atividade de Desenvolvimento Web da FIAP. É basicamente a tela de registrar aporte ou resgate, com o sistema de pontos da fintech.

## Como abrir o projeto

É só abrir o arquivo `index.html` direto no navegador (Chrome, Edge ou Firefox). Não precisa instalar nada, o Tailwind carrega sozinho pela internet.

## O que tem na tela

- Campo pra colocar o valor da operação
- Escolha entre Aporte e Resgate (muda a cor e os pontos)
- Dropdown com alguns ativos reais (PETR4, VALE3, Tesouro, etc)
- Mostra na direita quantos pontos a operação vai gerar

Eu deixei os pontos dinâmicos: no aporte ele divide o valor por 100, e no resgate fica zero. Achei que fazia mais sentido do que ficar fixo.

## Estrutura dos arquivos

```
monaco-fintech/
├── index.html
├── style.css
└── README.md
```

