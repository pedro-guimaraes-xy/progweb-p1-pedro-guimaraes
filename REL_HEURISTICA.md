# Relatório de Avaliação Heurística

**Aluno:** Pedro Henrique Almeida Guimarães
**Projeto:** Academia Manager
**Disciplina:** Programação Web

## Lighthouse - Acessibilidade

- Antes das correções: 94
- Depois das correções: 100

![Lighthouse antes](docs/s6/lighthouse-antes.png)

![Lighthouse depois](docs/s6/lighthouse-depois.png)

## Problema 1

- Onde: Botão de alteração do tema.
- O que observei: O texto do botão Claro apresenta pouco contraste com o fundo.
- Heurística: 4 - Consistência e padrões.
- Gravidade: 2.
- Categoria: Acessibilidade.
- Correção proposta: Alterar as cores do botão para melhorar o contraste.
- Evidência: ![Problema 1](docs/s6/p1.png)

## Problema 2

- Onde: Dashboard.
- O que observei: O texto de orientação do painel apresenta pouco contraste com o fundo.
- Heurística: 4 - Consistência e padrões.
- Gravidade: 2.
- Categoria: Acessibilidade.
- Correção proposta: Utilizar uma cor de texto com contraste adequado.
- Evidência: ![Problema 2](docs/s6/p2.png)

## Problema 3

- Onde: Operações de cadastro e exclusão.
- O que observei: Após realizar uma operação, não há indicação clara de onde ficou o foco do teclado.
- Heurística: 7 - Flexibilidade e eficiência de uso.
- Gravidade: 3.
- Categoria: SPA.
- Correção proposta: Direcionar o foco para um elemento adequado após cada operação.
- Evidência: ![Problema 3](docs/s6/p3.png)

## Problema 4

- Onde: Formulário de cadastro de alunos.
- O que observei: O sistema permite o cadastro com e-mail inválido.
- Heurística: 5 - Prevenção de erros.
- Gravidade: 3.
- Correção proposta: Adicionar uma validação ao campo de e-mail.
- Evidência: ![Problema 4](docs/s6/p4.png)

## Problema 5

- Onde: Lista de alunos.
- O que observei: Não existe uma opção de pesquisa para localizar alunos cadastrados.
- Heurística: 7 - Flexibilidade e eficiência de uso.
- Gravidade: 2.
- Correção proposta: Adicionar um campo de pesquisa por nome ou e-mail.
- Evidência: ![Problema 5](docs/s6/p5.png)

## Teste do teclado

Foi possível navegar pelo sistema utilizando Tab e visualizar
o foco. Entretanto, após determinadas operações, o foco
não foi direcionado para um elemento claramente identificável.

## Correções feitas

## Correções feitas

- Problema 1: Foi corrigido o contraste do botão de tema,
  melhorando sua legibilidade.
  Commit: s6: corrige problema 1 - contraste do botao de tema

- Problema 4: Foi habilitada a validação do campo de e-mail,
  impedindo o cadastro com formato inválido.
  Commit: s6: corrige problema 4 - validacao do email

## Resumo

A avaliação identificou cinco problemas relacionados à
acessibilidade e à usabilidade do sistema.

Problemas selecionados para o Projeto 2:

- Problema 2: Melhorar o contraste do texto do dashboard.
- Problema 3: Melhorar o gerenciamento do foco.
- Problema 5: Adicionar uma pesquisa na lista de alunos.
