## Diagrama de Classe de Domínio

![https://i.imgur.com/MeEPS9W.png](https://i.imgur.com/MeEPS9W.png)

**Comprador**
|Campos | Descrição|
|-------------|-------|
|Nome|	Nome do comprador|
|Gênero| Gênero do comprador|
|Data de nascimento| Data de nascimento do comprador|
|Endereço de cobrança| Endereço de cobrança do comprador|
|Método de pagamento| Método de pagamento preferencial do comprador|

---

**Vendedor**
|Campos | Descrição|
|-------------|-------|
|Nome|	Nome do vendedor|
|CPF| CPF do vendedor|
|Genero| Genero do vendedor|
|Data de nascimento| Data de nascimento do vendedor|
|Endereço de cobrança| Endereço de cobrança do vendedor|
|Método de pagamento| Método de pagamento prefencial do vendedor|

---

**Pedido**
|Campos | Descrição|
|-------------|-------|
|Data| Data do pedido |
|Status| Status do pedido: Aprovado, Cancelado, Entregue|

---

**Cupom de Desconto**
|Campos | Descrição|
|-------------|-------|
|Tipo de Desconto| Porcentagem, Frete e Cash disponível na plataforma|
|Valor| Valor do frete ou Valor do cash disponível na plataforma|
|Código| Porcentagem do cupom de desconto |

---

**Jogo**
|Campos | Descrição|
|-------------|-------|
|Nome|	Nome do jogo|
|Valor| Valor do jogo|
|Descrição| Descrição do jogo|


---

**Promoção**
|Campos | Descrição|
|-------------|-------|
|Tipo de promoção| Porcentagem, Frete e Cash em relação ao jogo|
|Valor| Valor da promoção|


---

**Billing**
|Campos | Descrição|
|-------------|-------|
|Tipo|	Método de pagamento escolhido |
|Número do cartão| Números na frente do cartão|
|Validade do cartão| Data de validade do cartão|
|CVV do Cartão| Código de segurança do cartão|
|Código boleto| Código de barras do boleto|
|Chave do PIX| CPF, email, telefone ou chave aleatória|
|Data de compra| Data em que a compra foi realizada|
