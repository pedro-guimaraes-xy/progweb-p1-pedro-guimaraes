# S6 - Parte A - Avaliação heurística

Avaliador: Pedro Henrique Almeida Guimarães

| #   | Onde              | O que observei                                              | Heurística | Gravidade |
| --- | ----------------- | ----------------------------------------------------------- | ---------- | --------- |
| 1   | Formulário        | Campos com nomes técnicos e pouco intuitivos                | 2          | 3         |
| 2   | Botão de cadastro | O texto do botão não indica claramente que salva um cliente | 2          | 2         |
| 3   | Página            | Textos muito claros e difíceis de ler                       | 4          | 3         |
| 4   | Formulário        | Os campos não possuem rótulos permanentes                   | 6          | 3         |
| 5   | Tabela            | A opção de edição aparece abreviada como alt                | 6          | 2         |
| 6   | Tabela            | A opção de exclusão possui apenas um X                      | 4          | 2         |
| 7   | Cabeçalho         | Exibe informações técnicas desnecessárias                   | 8          | 1         |
| 8   | Formulário        | Não informa o formato correto do CPF                        | 5          | 3         |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47
- Depois do conserto 1: 93
- Depois do conserto 2: 100
- Depois do conserto 3: (coloque a nota final)

## Teste do teclado

- Antes: O foco é visível durante a navegação com Tab, porém não foi possível cadastrar um cliente utilizando apenas o teclado.
- Depois: Pendente.

## Teste do teclado

- Antes: O foco era visível durante a navegação, porém não era possível cadastrar clientes utilizando apenas o teclado.
- Depois: Foi possível cadastrar, editar e remover clientes utilizando Tab e Enter.

## Correções realizadas

- Conserto 1: Melhorias na estrutura HTML e na linguagem da interface.
- Conserto 2: Melhoria do contraste e do foco.
- Conserto 3: Rótulos nos campos, botões acessíveis, mensagens de status, confirmação de exclusão e gerenciamento do foco.
