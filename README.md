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

## O que eu fiz diferente do protótipo

Mantive o visual bem parecido com o que a gente tinha desenhado (fundo escuro + detalhes em dourado). Mas fiz algumas melhorias:

- Coloquei opções reais no campo de ativo pra ficar mais coerente com o modelo de dados
- Deixei mais responsivo (funciona melhor no celular)
- Os pontos agora atualizam conforme o valor que a pessoa digita
- Coloquei um feedback visual quando registra a operação

Separei o HTML e o CSS certinho como a atividade pedia.

## Estrutura dos arquivos

```
monaco-fintech/
├── index.html
├── style.css
└── README.md
```

