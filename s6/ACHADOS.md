# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Renan Martins

| # | Onde | O que observei | Heurística | Gravidade (0–4) | Resolvido no |
|---|------|----------------|------------|-----------------|--------------|
| 1 | Ao abrir a página, salvar ou remover | Nada avisa que está carregando ou salvando; a tela fica parada por cerca de 1 segundo | 1 (visibilidade do status) | 3 | Conserto 3 |
| 2 | Depois de salvar ou remover | Não há mensagem confirmando que a ação deu certo | 1 (visibilidade do status) | 2 | Conserto 3 |
| 3 | Título da página e subtítulos | Aparecem textos técnicos: "SISBANK :: MÓDULO CAD_CLI v0.3" e "GET /clientes" | 2 (mundo real) | 2 | Conserto 1 |
| 4 | Campos do formulário | Os campos se chamam "nm_cliente", "nr_doc" e "ds_email" | 2 (mundo real) | 3 | Conserto 3 |
| 5 | Botão de salvar | Está escrito "POST" | 2 (mundo real) | 3 | Conserto 3 |
| 6 | Edição de cliente | Não existe botão para cancelar a edição | 3 (controle e liberdade) | 3 | Conserto 3 |
| 7 | Botões de salvar e remover | Salvar é vermelho e remover é verde, o contrário da convenção | 4 (consistência e padrões) | 3 | Conserto 3 |
| 8 | Botão "✕" | O cliente é removido com um clique, sem confirmação nem opção de desfazer | 5 (prevenção de erros) | 4 | Conserto 3 (confirmação) |
| 9 | Botão "POST" | Continua clicável enquanto salva, permitindo envios repetidos | 5 (prevenção de erros) | 2 | Conserto 3 |
| 10 | Campos do formulário | Ao começar a digitar, o nome do campo desaparece | 6 (reconhecer em vez de lembrar) | 3 | Conserto 3 |
| 11 | Edição de cliente | Depois de clicar em "alt", nada indica que a tela está em modo de edição nem quem está sendo editado | 6 (reconhecer em vez de lembrar) | 3 | Conserto 3 |
| 12 | Ações da tabela | As ações aparecem como "alt" e "✕", em letra minúscula e sem explicação | 6 (reconhecer em vez de lembrar) | 2 | Conserto 3 |
| 13 | Formulário | A tecla Enter não envia os dados | 7 (flexibilidade e eficiência) | 3 | Conserto 3 |
| 14 | Lista de clientes | Não há busca nem filtro para quando a lista crescer | 7 (flexibilidade e eficiência) | 2 | Não resolvido |
| 15 | Cabeçalho e tabela | Aparecem informações de desenvolvedor: versão, ambiente, contador de requisições e coluna "id" | 8 (estético e minimalista) | 2 | Conserto 3 |
| 16 | Mensagem de erro | Aparece só "Erro 422" ou "Erro 409", sem dizer o que houve ou como corrigir | 9 (reconhecer e sair do erro) | 4 | Conserto 3 |
| 17 | Mensagem de erro | É minúscula, clara, fica no canto da tela e some em 2 segundos | 9 (reconhecer e sair do erro) | 3 | Conserto 3 |
| 18 | Campo de CPF após um erro | A borda do CPF fica vermelha mesmo quando o problema está em outro campo | 9 (reconhecer e sair do erro) | 2 | Conserto 3 |
| 19 | Campo de CPF | Não há dica de que o CPF deve ter só os 11 números | 10 (ajuda e documentação) | 3 | Conserto 3 |
| 20 | Textos da página | Cinza-claro sobre fundo claro, difícil de ler | Acessibilidade (WCAG: perceptível) | 3 | Consertos 2 e 3 |
| 21 | Navegação por teclado | Não dá para ver onde está o foco | Acessibilidade (WCAG: operável) | 4 | Conserto 2 |
| 22 | Botões "POST" e "✕" | O Tab não chega neles; sem mouse não é possível cadastrar nem remover | Acessibilidade (WCAG: operável) | 4 | Conserto 3 |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47
- Depois do Passo A6: 93
- Depois do Passo A7: 100
- Depois do Passo A8: 100

## Teste do teclado

- Antes: consegui cadastrar um cliente só com o teclado? Não. O foco é invisível, o Tab não chega no "POST" e o Enter não envia.
- Depois: Sim. O foco é visível, o Tab chega em todos os campos e botões (inclusive Editar e Remover) e o Enter envia o formulário.