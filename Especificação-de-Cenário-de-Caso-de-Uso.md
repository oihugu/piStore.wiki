## Regras de negócio

* RN1. As contas de acesso só serão criadas após a validação do e-mail do solicitante.
* RN2. O link de validação de e-mail expira em 1 hora.
* RN3. O reembolso de jogos fora da nossa plataforma só poderão ser feitos se o produto não for ativado e se estiver dentro do prazo de 1 dia.
* RN4. O reembolso de jogos dentro da nossa plataforma só poderão ser feitos se o usuário jogou o jogo por menos de uma hora e se estiver dentro do prazo de 1 dia.
* RN5. Quando o vendedor cria um anúncio de um jogo de outra plataforma ele deverá deixar as _keys_ dos produtos no nosso site.
* RN6. Um anúncio só pode ser removido pelo vendedor que o criou.
* RN7. Usuários (comprador ou vendedor) precisam estar logados para realizar uma compras ou vendas.

## Caso de uso - CU0001 - Retirar anúncio

### Fluxo Principal
1. O vendedor realiza o login na plataforma.
2. O vendedor vai para a página na qual pode visualizar os anúncios postados por ele.
3. O vendedor vai para a página específica do anúncio que ele quer remover.
4. O vendedor clica no botão de remover anúncio.
5. O sistema pede uma verificação adicional do usuário.
6. O sistema remove o anúncio da plataforma.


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
|Pré-Condições|	O vendedor possui algum anúncio publicado|
|Pós-Condições| O anúncio que o vendedor removeu não está mais listado na nossa plataforma|



### Informações específicas


* Atores: Vendedor
* Nome: Retirar anúncio
* Descrição: Tendo um vendedor na plataforma que possua um anúncio cujo o estoque não tenha sido completamente vendido que queira retirar esse anúncio da plataforma, ele entraria nesse caso de uso.
* Regras de negócio envolvidas: RN6
* Identificador do caso de uso: CU0001
* Aluno: Hugo Amorim Martins

## Caso de uso - CU0002 - Finalizar compra

### Fluxo Principal
1. O comprador adiciona jogos ao carrinho.
3. O comprador finaliza a compra.
4. O sistema verifica se o comprador está logado.
5. O sistema solicita método de pagamento.
6. O sistema valida forma de pagamento.
6. O sistema verifica se o comprador tem cadastro de informações pessoais.
7. O sistema exibe comprovante de compra e libera o jogo.

### Fluxo Alternativos

1. O comprador não está logado na plataforma
   
   1. O sistema informa que é necessário realizar login.
   2. O comprador realiza o login.
   3. O sistema valida dados de acesso.
   3. Volta para o fluxo principal.

2. O comprador não possui uma conta na plataforma
   
   1. O sistema informa que é necessário realizar login.
   2. O comprador vai para a parte de registro de usuário na plataforma.
   3. Vai para o fluxo CU0004 - Registro.
   3. Volta para o fluxo principal.

3. Caso a opção de pagamento seja boleto bancário

   1. O sistema verifica método de pagamento.
   2. Se o comprador escolheu a opção de boleto bancário.
   3. O sistema aguarda o banco autorizar o pagamento desse boleto.
   4. O sistema envia um comprovante de processamento da compra.


|Retirar anúncio|Pré e Pós condições|
|-------------|-------|
|Pré-Condições|	O comprador adiciona jogos ao carrinho.|
|Pós-Condições| O sistema libera o jogo após a compra for efetuada por um cartão de crédito/débito. E caso o método de pagamento for boleto bancário, o sistema não libera o jogo até o banco autorizar a compra. | 
        

### Informações específicas


* Atores: Comprador
* Nome: Finalizar compra
* Descrição: Um comprador interessado em efetuar a compra de jogos na nossa loja online, passaria por todo esse processo de caso de uso especificado acima.
* Regras de negócio envolvidas: RN7
* Identificador do caso de uso: CU0002
* Aluno: Maria Laura Miranda Tenorio

## Caso de uso - CU0003 - Realizar reembolso

### Fluxo Principal
1. O cliente vai para página na qual pode visualizar seus jogos comprados.
2. O cliente seleciona qual jogo deseja reembolsar.
3. O sistema pede uma segunda confirmação por e-mail ao usuário.
4. O usuário confirma que deseja realizar o processo de reembolso.
5. O sistema confirma se os requisitos para o reembolso foram atingidos.
6. O sistema realiza o processo de reembolso ao cliente.


### Fluxo Alternativos

1. O cliente não fez login.

     1.	O sistema informa que é necessário fazer login.
     2.	O sistema redireciona o cliente a página de login.
     3.	O cliente insere seus dados.
     4.	O sistema valida o login.
     5.	Retorna ao fluxo principal.

2. O cliente não possui nenhum jogo.

     1.	O sistema informa que não há reembolso disponível.
     2.	O sistema mostra uma opção para redirecionar o cliente a loja.

3. O pedido não atinge os requisitos para o reembolso.

     1.	O sistema avisa ao usuário que o reembolso não pode ser efetivado nesse produto.
     2. Retorna ao fluxo principal.

4. O cliente não aceitou a confirmação por e-mail.
  
     1.	O sistema avisa ao usuário que a solicitação foi cancelada.
     2.	Retorna ao fluxo principal.



|Retirar anúncio|Pré e Pós condições|
|-------------|-------|
|Pré-Condições|	O cliente possui algum jogo elegível ao reembolso.|
|Pós-Condições| O sistema retira o jogo da conta do cliente e seu dinheiro é reembolsado. | 
        

### Informações específicas


* Atores: Comprador
* Nome: Realizar reembolso
* Descrição: Caso de uso utilizado por clientes que possuam jogos elegíveis ao reembolso e desejam conseguir seu dinheiro de volta.
* Regras de negócio envolvidas: RN3 e RN4
* Identificador do caso de uso: CU0003
* Aluno: Felipe Jimenez Clauzet

##Caso de uso - CU0004 - Registro de usuários

###Fluxo principal 

1. O usuário entra no site da plataforma.
2. O usuário acessa a opção de criar uma conta.
3. O usuário insere os dados necessários para a criação da conta.
4. O usuário recebe um link de validação no seu e-mail.
5. O sistema apenas valida a criação de conta caso o usuário acesse o link.

###Fluxos Alternativos

1. O e-mail do cliente já foi utilizado

   i. O sistema informa que o e-mail já foi utilizado.
   ii. O sistema mostra uma opção para recuperar a conta para aquele e-mail.
   iii. O cliente vai para a janela de recuperação de conta.
   iv. O sistema pede para o cliente confirmar o e-mail.
   v. O sistema envia os dados para o e-mail enviado para o cliente.

2. A senha não atende às especifiçãoes

   i. O sistema informa que a senha não é valida.
   ii. O usuário digita uma senha nova (deve atender às especificações).
   iii. O sistema verifica novamente se a senha é valida ou não.

3. O nome de usuário não atende às especificações

   i. O sistema informa que o nome de usuário não é valido.
   ii. O usuário digita um nome do usuário (deve atender às especificações).
   iii. O sistema verifica novamente se o nome de usuário é valida ou não.

4. O usuário não possui cartão de crédito/débito

   i. O usuário pode inserir esses dados depois pela sua página de usuário no site



|Retirar anúncio|Pré e Pós condições|
|-------------|-------|
|Pré-Condições| O usuário não possui conta|
|Pós-Condições| O usuário possui uma conta|



### Informações específicas


* Atores: Usuário
* Nome: Registro de usuários
* Descrição: Criação de conta para novos usuário, seja ele um vendendor ou um cliente, para que ele desfrute da nossa plataforma.
* Regras de negócio envolvidas: RN1 e RN2
* Identificador do caso de uso: CU0004
* Aluno: Nathan Campos Ribeiro da Silva