# Controle de Níveis de Água

## Descrição

Este projeto foi desenvolvido para simular o monitoramento de um reservatório de água utilizando a linguagem Python e a biblioteca Colorama.

O sistema exibe mensagens coloridas no terminal de acordo com o nível atual do reservatório, facilitando a identificação da situação da água.

## Tecnologias Utilizadas

* Python 3
* Biblioteca Colorama

## Funcionalidades

* Armazenamento dos níveis do reservatório em uma lista;
* Utilização de funções para definir as cores das mensagens;
* Exibição de alertas coloridos no terminal;
* Restauração automática das configurações padrão do terminal.

## Níveis do Reservatório

| Nível | Situação              | Cor      |
| ----- | --------------------- | -------- |
| 1     | Muito baixo (crítico) | Vermelho |
| 2     | Baixo                 | Amarelo  |
| 3     | Médio                 | Verde    |
| 4     | Alto                  | Ciano    |
| 5     | Muito alto (alerta)   | Azul     |

## Como Executar

1. Instale a biblioteca Colorama:

```bash
pip install colorama
```

2. Execute o programa:

```bash
python controle_agua.py
```

## Estrutura do Projeto

```text
controle-niveis-agua/
│
├── controle_agua.py
└── README.md
```

## Autor

Valéria Evaristo

## Objetivo Acadêmico

Atividade desenvolvida para praticar os conceitos de listas, funções, bibliotecas externas e organização de código em Python.
