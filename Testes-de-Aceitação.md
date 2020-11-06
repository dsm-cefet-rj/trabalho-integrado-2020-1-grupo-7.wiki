# TESTES DE ACEITAÇÃO
Nesta seção será apresentado os testes de aceitação para cada um dos requisitos do sistema.

### 1. Criar Conta
Fluxo Principal:<br>
Dado: que não existe o usuário cadastrado no sistema.<br>
Quando: o usuário insere o e-mail, login e senha (informações necessárias para cadastro).<br>
Então: o usuário é cadastrado no banco de dados com sucesso.<br>

### 2. Efetuar Login
Fluxo Principal:<br>
Dado: que existe o usuário cadastrado e ativo no sistema.<br>
Quando: o usuário entra com o login e senha, e clica no botão ”Entrar”.<br>
Então: o sistema autêntica o usuário com sucesso.<br>
<br>
Fluxo Alternativo 1:<br>
Dado: que existe o usuário cadastrado e ativo no sistema.<br>
Quando: o usuário entra com o login e clica no botão “Esqueci minha senha”.<br>
Então: o sistema envia um e-mail com a senha aleatória gerada para acesso.<br>
<br>
Fluxo Alternativo 2:<br>
Dado: que existe o usuário cadastrado e ativo no sistema, com senha aleatória gerada.<br>
Quando: o usuário entra com o login e a senha aleatória gerada, e clica no botão ”Entrar”.<br>
Então: o sistema autêntica o usuário com sucesso.<br>
<br>
### 3. Efetuar Logout
Fluxo Principal:<br>
Dado: que o usuário está autenticado no sistema.<br>
Quando: o usuário escolhe a opção de deslogar do sistema.<br>
Então: o usuário é deslogado (desautenticado) do sistema com sucesso.<br>
<br>
### 4. Buscar Produto
Fluxo Principal:<br>
Dado: que o campo de digitação para a busca de produtos está aberto.<br>
Quando: o usuário digita uma string de busca e clica no botão de realizar a busca.<br>
Então: o sistema retorna todos os produtos existentes no banco de dados que possuem relação com
essa string de busca.<br>
<br>
### 5. Filtrar Produto
Fluxo Principal:<br>
Dado: que a tela de filtro de busca está aberta.<br>
Quando: o usuário clica no botão com o nome da categoria desejada (Bijuterias, Calçados,
Cosméticos, Eletrônicos, Escritórios ou Roupas) e/ou na condição do produto (Novo ou Usado).<br>
Então: o sistema retorna todos os produtos existentes no banco de dados com a categoria e/ou
condição do produto selecionados.<br>
<br>
### 6. Criar Anúncio
Fluxo Principal:<br>
Dado: que o usuário está autenticado no sistema.<br>
Quando: o usuário entra com a foto, nome, condição, categoria, preço, quantidade de itens,
disponibilidade do produto, e as informações para contado (informações necessárias para cadastro).<br>
Então: o produto é cadastrado no banco de dados com sucesso.<br>
<br>
### 7. Editar Anúncio
Fluxo Principal:<br>
Dado: que o usuário está autenticado no sistema e possui ao menos um anúncio cadastrado.<br>
Quando: o usuário preenche apenas os dados que deseja alterar no anúncio e clica em “Enviar”.<br>
Então: o sistema salva os dados alterados no banco de dados com sucesso.<br>
<br>
### 8. Visualizar Anúncio
Fluxo Principal:<br>
Dado: que existe pelo menos um anúncio publicado no sistema e o usuário se encontra na tela de
listagem de anúncios.<br>
Quando: o usuário seleciona o anúncio desejado.<br>
Então: o sistema abre a tela de descrição do anúncio com os seus detalhes.<br>
<br>
### 9. Excluir Anúncio
Fluxo Principal:<br>
Dado: que o usuário está autenticado no sistema, possui ao menos um anúncio cadastrado.<br>
Quando: o usuário seleciona o anúncio que deseja excluir, clica na opção “Excluir” e clica em “Sim”
após o sistema apresentar uma caixa para confirmação de exclusão.<br>
Então: o sistema exclui os dados do anúncio do banco de dados com sucesso.<br>
<br>
Fluxo Alternativo:<br>
Dado: que o usuário está autenticado no sistema e possui ao menos um anúncio cadastrado.<br>
Quando: o usuário seleciona o anúncio que deseja excluir, clica na opção “Excluir” e clica em “Não”
após o sistema apresentar uma caixa para confirmação de exclusão.<br>
Então: o sistema NÃO exclui os dados do anúncio do banco de dados.<br>