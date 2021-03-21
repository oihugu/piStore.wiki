## Regras de negócio

* RN1. As contas de acesso só serão criadas após a validação do e-mail do solicitante.
* RN2. O link de validação de e-mail expira em 1 hora.
* RN3. O reembolso de jogos fora da nossa plataforma só poderão ser feitos se o produto não for ativado e se estiver dentro do prazo de 1 dia.
* RN4. O reembolso de jogos dentro da nossa plataforma só poderão ser feitos se o usuário jogou o jogo por menos de uma hora e se estiver dentro do prazo de 1 dia.
* RN5. Quando o vendedor cria um anúncio de um jogo de outra plataforma ele deverá deixar as _keys_ dos produtos no nosso site.
* RN6. Um anúncio só pode ser removido pelo vendedor que o criou.
* RN7. Cliente precisa estar logado para realizar uma compra

## Caso de uso - CU0001 - Retirar anúncio

### Fluxo Principal
1. O vendedor realiza o login na plataforma.
1. O vendedor vai para a página na qual pode visualizar os anúncios postados por ele.
1. O vendedor vai para a página específica do anúncio que ele quer remover.
1. O vendedor clica no botão de remover anúncio.
1. O sistema pede uma verificação adicional do usuário.
1. O sistema remove o anúncio da plataforma.


### Fluxo Alternativos

1. O vendedor não possui nenhum anúncio publicado
   
   1. O sistema mostra a página de visualização vazia com a opção de adicionar um novo anúncio.
   2. O vendedor adiciona um anúncio
   3. Volta para o fluxo principal

2. O vendedor não possui uma conta
   
   1. O sistema redireciona o vendedor para a página de criação de conta.
   2. O vendedor cria uma conta
   3. Vai para o fluxo alternativo 1

3. Todo o estoque daquele vendedor naquele anúncio foi vendido

   1. O sistema não mostra o botão de remover anúncio na página do anúncio



|Retirar anúncio|Pré e Pós condições|
|-------------|-------|
|Pré-Condições|	O cliente possui algum anúncio publicado|
|Pós-Condições| O anúncio que o cliente removeu não está mais listado na nossa plataforma|



### Informações específicas


* Atores: Vendedor
* Nome: Retirar anúncio
* Descrição: Tendo um vendedor na plataforma que possua um anúncio cujo o estoque não tenha sido completamente vendido que queira retirar esse anúncio da plataforma, ele entraria nesse caso de uso.
* Regras de negócio envolvidas: RN6
* Identificador do caso de uso: CU0001
* Aluno: Hugo Amorim Martins

## Caso de uso - CU0002 - Finalizar compra

### Fluxo Principal
1. O vendedor realiza o login na plataforma.
1. O vendedor vai para a página na qual pode visualizar os anúncios postados por ele.
1. O vendedor vai para a página específica do anúncio que ele quer remover.
1. O vendedor clica no botão de remover anúncio.
1. O sistema pede uma verificação adicional do usuário.
1. O sistema remove o anúncio da plataforma.


### Fluxo Alternativos

1. O vendedor não possui nenhum anúncio publicado
   
   1. O sistema mostra a página de visualização vazia com a opção de adicionar um novo anúncio.
   2. O vendedor adiciona um anúncio
   3. Volta para o fluxo principal

2. O vendedor não possui uma conta
   
   1. O sistema redireciona o vendedor para a página de criação de conta.
   2. O vendedor cria uma conta
   3. Vai para o fluxo alternativo 1

3. Todo o estoque daquele vendedor naquele anúncio foi vendido

   1. O sistema não mostra o botão de remover anúncio na página do anúncio



|Retirar anúncio|Pré e Pós condições|
|-------------|-------|
|Pré-Condições|	O cliente possui algum anúncio publicado|
|Pós-Condições| O anúncio que o cliente removeu não está mais listado na nossa plataforma|



### Informações específicas


* Atores: Comprador
* Nome: Finalizar compra
* Descrição: Tendo um vendedor na plataforma que possua um anúncio cujo o estoque não tenha sido completamente vendido que queira retirar esse anúncio da plataforma, ele entraria nesse caso de uso.
* Regras de negócio envolvidas: RN7
* Identificador do caso de uso: CU0002
* Aluno: Maria Laura Miranda Tenorio


