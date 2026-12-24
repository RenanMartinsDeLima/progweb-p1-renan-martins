# Relatório de Avaliação Heurística — Projeto 1

- Autor(a): Renan Martins de Lima
- Projeto: Painel de cinema para cadastro de clientes e ingressos
- O que foi avaliado: frontend local
- Navegador: <Chrome ou Edge, com a versão>

## Lighthouse (Acessibilidade, Desktop)

- Antes das correções: 100 / 100 ![Lighthouse antes](docs/s6/lighthouse-antes.png)
- Depois das correções: 100 / 100 ![Lighthouse depois](docs/s6/lighthouse-depois.png)

## Teste do teclado

- Consegui cadastrar um item só com o teclado? sim
- O foco é visível? sim
- Depois de remover um item, o foco foi para: o início da página (o botão que tinha o foco deixa de existir)

## Problema 1
- Onde: tabela de ingressos, botão "Editar"
- O que observei: os campos são preenchidos, mas o botão continua "Adicionar ingresso" e não aparece "Cancelar". Ao enviar, é criado um novo ingresso em vez de alterar o escolhido
- Heurística violada: 1 (visibilidade do status do sistema)
- Gravidade: 4
- Correção proposta: remover a linha `el.form.status.value` de `ingressoView.preencherForm`, pois o formulário não tem campo de status e o erro interrompe a edição
- Evidência: ![Edição de ingresso sem mudar de modo](docs/s6/p1.png)

## Problema 2
- Onde: aviso no topo da página, ao salvar ou remover ingresso
- O que observei: a mensagem de erro ou sucesso aparece no topo, longe do formulário de ingressos; dependendo do tamanho da tela, fica fora da área visível
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro)
- Gravidade: 3
- Correção proposta: mostrar a mensagem perto do formulário que a gerou e, no erro, levar o foco ao campo com problema
- Evidência: ![Aviso longe do formulário](docs/s6/p2.png)

## Problema 3
- Onde: aviso de ingressos
- O que observei: aparecem "Ingresso removida." e "Ingresso aberto."
- Heurística violada: 4 (consistência e padrões)
- Gravidade: 1
- Correção proposta: usar "Ingresso removido." e "Ingresso adicionado."
- Evidência: ![Texto do aviso](docs/s6/p3.png)

## Problema 4
- Onde: confirmação de remoção
- O que observei: a pergunta mostra só o número ("Remover o cliente #3?"), sem o nome
- Heurística violada: 6 (reconhecer em vez de lembrar)
- Gravidade: 3
- Correção proposta: incluir o nome do cliente na pergunta; no ingresso, o nome do cliente e o assento
- Evidência: ![Confirmação só com o número](docs/s6/p4.png)

## Problema 5
- Onde: formulário de ingressos, campo "Assento"
- O que observei: não há dica sobre quais números de assento são válidos, e o campo aceita digitar zero ou negativo
- Heurística violada: 5 (prevenção de erros)
- Gravidade: 3
- Correção proposta: definir `min` e `max` conforme a sala, validar no envio e mostrar a faixa ao lado do campo
- Evidência: ![Assento negativo no formulário](docs/s6/p5.png)

## Correções feitas

| Problema | O que mudei | Commit |
|----------|-------------|--------|
| 1 | A edição de ingresso volta a funcionar e altera o registro escolhido | s6: relatorio de avaliacao heuristica do frontend |
| 4 | A confirmação de remoção mostra o nome do cliente (e o assento, no ingresso) | s6: relatorio de avaliacao heuristica do frontend |
| 5 | O assento só aceita inteiros de 1 a 100, com a faixa indicada ao lado do campo | s6: relatorio de avaliacao heuristica do frontend |

## Resumo

- Total de problemas: 5
- De gravidade 3 ou 4: 4
- De acessibilidade: 2 · Específicos de SPA: 2
- Os 3 que vou resolver no Projeto 2 (protótipo da próxima semana):
  1. Problema 1
  2. Problema 4
  3. Problema 5
